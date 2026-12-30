+++
author = "Jos van der Til"
title = "Running a private PKI with Step CA and Azure Key Vault"
date  = 2026-12-22T00:30:00+01:00
type = "post"
tags = [ "Azure", "PKI", "Step CA" ]
aiassisted = true
+++

I wanted to run a private certificate authority (CA) for the services in my environment without storing the signing keys on the server running the CA.

There are several ways to go about this. I thought this [tiny CA using a Raspberry Pi and a YubiKey](https://smallstep.com/blog/build-a-tiny-ca-with-raspberry-pi-yubikey/) was pretty cool.
A (somewhat more boring) alternative is to store the keys in Azure Key Vault or AWS Key Management Service (KMS).
As I already have a number of resources in Azure, I went with Azure Key Vault.

For the CA itself I went with Step CA. One of the things I like about it is that it comes with a command line tool you can use to request and renew certificates on the machines that need them.
Step CA also has provisioners that allow you to use the identity of a VM in the cloud to request a certificate. It even supports ACME.

I'm running Step CA on a Debian 13 VM. I opted for a VM for the additional isolation it gives me over an LXC container.

By enrolling the VM in Azure Arc I get a system-assigned managed identity which I can use to access Azure Key Vault.
This saves me having to store a client secret on the VM. More importantly, I don't have to keep track of when it expires, create a new one for the service principal and update the configuration on the VM.

This is what the setup looks like.

```mermaid
flowchart LR
    Client[Client]

    subgraph VM["Debian 13 VM"]
        CA[Step CA]
        Arc[Azure Arc Agent]
    end

    subgraph Azure
        MI[Managed Identity]
        Intermediate[Intermediate Key Vault]
        Root[Root Key Vault]
    end

    Client -->|Certificate request| CA
    CA -->|Signed certificate| Client
    CA -->|Request token| Arc
    Arc --> MI
    CA -->|Sign certificates| Intermediate
    CA -.->|Setup and rotation only| Root
```

I keep the root key in a separate Key Vault as I only need it when signing a new intermediate CA certificate. For day-to-day use Step CA only needs access to the Key Vault containing the intermediate key.

I’ve used example names throughout. Replace them with the names from your own setup.

## Install Step CA and the Azure KMS plugin

Run the following commands as root on the VM to add the [Smallstep repository](https://smallstep.com/docs/step-ca/installation/) and install the CLI and service.

```sh
apt update && apt install -y --no-install-recommends curl sudo gpg ca-certificates

install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://packages.smallstep.com/keys/apt/repo-signing-key.gpg \
  -o /etc/apt/keyrings/smallstep.asc
cat > /etc/apt/sources.list.d/smallstep.sources <<'EOF'
Types: deb
URIs: https://packages.smallstep.com/stable/debian
Suites: debs
Components: main
Signed-By: /etc/apt/keyrings/smallstep.asc
EOF

apt update && apt install -y step-cli step-ca
```

One thing that's easy to miss is that the Step CLI needs a separate plugin to use Azure Key Vault. If you haven't installed it you'll get an error along the lines of

```text
failed to get public key: exec: "step-kms-plugin": executable file not found in %PATH%
```

On Debian (amd64) you can install [step-kms-plugin](https://github.com/smallstep/step-kms-plugin/releases) as follows.

```sh
apt install -y libpcsclite1
KMS_VERSION="0.17.0"
curl -fLO "https://github.com/smallstep/step-kms-plugin/releases/download/v${KMS_VERSION}/step-kms-plugin_${KMS_VERSION}-1_amd64.deb"
dpkg -i "step-kms-plugin_${KMS_VERSION}-1_amd64.deb"
```

Keep the CA configuration and certificates in `/etc/step`, where Debian systems conventionally store service configuration. The CA also needs a writable location for its database, so use `/var/lib/step` for that runtime state:

```sh
useradd --system --home /var/lib/step --shell /usr/sbin/nologin step
mkdir -p /etc/step /var/lib/step/db
chown -R step:step /etc/step /var/lib/step
```

After enrolling the VM in Azure Arc, add the service account to the `himds` group. That lets the plugin obtain a token from the Azure Arc managed identity endpoint.

```sh
adduser step himds
```

## Choosing the key type and size

Step CA uses P-256 by default. For both the root and intermediate CA I've opted to use P-521, the largest of the [NIST elliptic curves supported by Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys-details).

There's no need to use the same curve throughout the certificate chain. You could use P-521 for the root CA, P-384 for the intermediate CA and still use P-256 for your web server.

Although you can [mix RSA and ECC keys in the same certificate chain](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.2.2), I'd stick to one or the other. Suppose you've opted for an RSA certificate for your web server to accommodate some older clients. If your intermediate CA signs that certificate using ECDSA, those clients still need to support ECDSA to verify the signature.

Azure Key Vault charges less per operation if you use a 2048-bit RSA key. I'd first consider how long you intend to use the key and whether it offers sufficient security for that period. As you'll see [further down](#what-does-this-cost), even with ECC keys it costs me about a cent a year to renew a certificate once a day.

{{< notice >}}
P-521 doesn't make the CA quantum resistant. On December 2nd the [NSA advised organisations responsible for US National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) to speed up their transition to post-quantum cryptography (PQC). One of the recommendations is to inventory where you're using algorithms that are vulnerable to quantum computers.

If I were setting up my CA today I'd seriously consider using ML-DSA for the root CA. I've opted for a validity of 20 years for my root certificate and I'd rather avoid having to distribute a new one to all my machines in a few years' time.

[Step CA added support for ML-DSA keys in version 0.31.0](https://github.com/smallstep/certificates/blob/v0.31.0/CHANGELOG.md) (provided it's built with Go 1.27 or newer). I'd still have to check whether all my clients can verify the signature on an intermediate CA certificate signed using ML-DSA.

Azure Key Vault doesn't support ML-DSA yet. Microsoft [announced a target of the end of 2027](https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/) for moving its critical products and services to hybrid cryptography. I haven't been able to find a date for ML-DSA support in Key Vault specifically.
{{< /notice >}}

## Configuring access to Azure Key Vault

I've assigned the managed identity the `Key Vault Crypto User` role on both Key Vaults. This allows Step CA to use the keys to sign certificates. It doesn't allow you to create the keys, so I've temporarily assigned myself the [Key Vault Crypto Officer role](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/security#key-vault-crypto-officer) on both Key Vaults as well.

In my own environment I use a combination of ACL and ROLE groups in Active Directory to manage these permissions. For the sake of simplicity I'll assign the roles directly in this example.

I'm assuming you've already created both Key Vaults with Azure RBAC enabled. Run the following commands on your own machine using the Azure CLI, signed in as a user who can assign roles on both vaults. You'll need the principal ID of the managed identity of the Azure Arc machine.

```sh
admin=$(az ad signed-in-user show --query id -o tsv)
identity="<principal ID of the Azure Arc machine>"
root=$(az keyvault show --name root-ca-vault --query id -o tsv)
intermediate=$(az keyvault show --name intermediate-ca-vault --query id -o tsv)

for vault in "$root" "$intermediate"
do
  az role assignment create --scope "$vault" \
    --assignee-object-id "$admin" --assignee-principal-type User \
    --role "Key Vault Crypto Officer"

  az role assignment create --scope "$vault" \
    --assignee-object-id "$identity" --assignee-principal-type ServicePrincipal \
    --role "Key Vault Crypto User"
done
```

## Creating the keys

The following commands create software protected keys. If you want to use HSM protected keys you'll need a Premium Key Vault and [`--protection hsm`](https://learn.microsoft.com/en-us/cli/azure/keyvault/key#az-keyvault-key-create).

```sh
az keyvault key create \
  --vault-name intermediate-ca-vault \
  --name ca-intermediate-key \
  --kty EC --curve P-521

az keyvault key create \
  --vault-name root-ca-vault \
  --name ca-root-key \
  --kty EC --curve P-521
```

That's all I need the Crypto Officer role for. Assuming you added these assignments just for this example, you can remove them again. Keep this shell open as we'll need the variables again in a minute.

```sh
for vault in "$root" "$intermediate"
do
  az role assignment delete --scope "$vault" \
    --assignee "$admin" --role "Key Vault Crypto Officer"
done
```

## Initializing Step CA

Back on the VM we can now initialize Step CA. Make a note of the provisioner password you enter here as you'll need it when requesting your first certificate.

```sh
sudo -u step env STEPPATH=/etc/step step ca init \
  --name "example.com CA" \
  --dns "ca.example.com" \
  --address ":9000" \
  --provisioner "admin@example.com"
```

By default `step ca init` generates both keys locally. The certificates it generates contain the public keys belonging to these local private keys, so simply pointing Step CA at the keys in Azure Key Vault won't work. We'll have to replace both certificates.

You can ignore the fingerprint printed by `step ca init` as it belongs to the root certificate we're about to overwrite. First we'll create a new root certificate using the root key in Azure Key Vault.

```sh
sudo -u step env STEPPATH=/etc/step step certificate create \
  --profile root-ca \
  --kms 'azurekms:vault=root-ca-vault' \
  --key 'azurekms:name=ca-root-key' \
  --not-after 175200h \
  "example.com Root CA" /etc/step/certs/root_ca.crt
```

Make a note of the fingerprint of the new root certificate. We'll need it later on when configuring the Step CLI on another machine.

```sh
step certificate fingerprint /etc/step/certs/root_ca.crt
```

We can now use the root key to sign the intermediate CA certificate.

```sh
sudo -u step env STEPPATH=/etc/step step certificate create \
  --profile intermediate-ca \
  --ca /etc/step/certs/root_ca.crt \
  --ca-kms 'azurekms:vault=root-ca-vault' \
  --ca-key 'azurekms:name=ca-root-key' \
  --kms 'azurekms:vault=intermediate-ca-vault' \
  --key 'azurekms:name=ca-intermediate-key' \
  --not-after 26280h \
  "example.com Intermediate CA" /etc/step/certs/intermediate_ca.crt
```

I've made the root certificate valid for approximately 20 years and the intermediate certificate for three. For the next three years Step CA can issue certificates for my servers using just the intermediate key.

This is why I opted to use two Key Vaults. Once the intermediate certificate has been signed I can remove the managed identity's role assignment on the root vault from my Azure CLI session.

```sh
az role assignment delete --scope "$root" \
  --assignee "$identity" --role "Key Vault Crypto User"
```

I'll need to grant access again when signing a new intermediate certificate. In the meantime the managed identity only has access to the intermediate vault.

## Configuring Step CA

Back on the VM, update the following settings in `/etc/step/config/ca.json`. This is only part of the file. Leave the other settings in place, in particular the `authority` section containing the provisioner we just created. For the database you only need to change `db.dataSource`.

```json
{
  "root": "/etc/step/certs/root_ca.crt",
  "crt": "/etc/step/certs/intermediate_ca.crt",
  "key": "azurekms:name=ca-intermediate-key;vault=intermediate-ca-vault",
  "kms": {
    "type": "azurekms"
  },
  "address": ":9000",
  "dnsNames": ["ca.example.com"],
  "db": {
    "type": "badger",
    "dataSource": "/var/lib/step/db"
  }
}
```

If you create a new version of the intermediate key in Key Vault before replacing the intermediate certificate, Step CA can end up using a key that doesn't match the certificate. To prevent this you can append `?version=` followed by the version of the key you used to create the certificate. You'll find it at the end of the key identifier in Azure Key Vault.

For example, the `key` setting would look like this for version `0123456789abcdef0123456789abcdef`.

```json
"key": "azurekms:name=ca-intermediate-key;vault=intermediate-ca-vault?version=0123456789abcdef0123456789abcdef"
```

We can now remove the two private keys generated by `step ca init`. The service only needs read access to the configuration and certificates. It can still write to its database in `/var/lib/step/db`.

```sh
rm /etc/step/secrets/root_ca_key /etc/step/secrets/intermediate_ca_key
chown -R root:step /etc/step
chmod -R u=rwX,g=rX,o= /etc/step
```

## Run and check the service

One of the nice things about having the database in a separate directory is that we can use [systemd](https://manpages.debian.org/trixie/systemd/systemd.exec.5.en.html) to make most of the filesystem read-only for Step CA. With `ProtectSystem=strict` I only have to make an exception for `/var/lib/step/db` using `ReadWritePaths`.

I've also disabled access to the home directories and given Step CA its own temporary directories. As I'm listening on port 9000 I don't need any special privileges to bind to the port, so I've left `CapabilityBoundingSet` empty.

```ini
[Unit]
Description=step-ca service
After=network-online.target himdsd.service
Wants=network-online.target
Requires=himdsd.service
StartLimitIntervalSec=30
StartLimitBurst=3

[Service]
Type=simple
User=step
Group=step
WorkingDirectory=/var/lib/step
Environment=STEPPATH=/etc/step
ExecStart=/usr/bin/step-ca /etc/step/config/ca.json
ExecReload=/bin/kill --signal HUP $MAINPID
Restart=on-failure
RestartSec=5
TimeoutStopSec=30

# Security hardening
AmbientCapabilities=
CapabilityBoundingSet=
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
NoNewPrivileges=yes
ProtectSystem=strict
ReadWritePaths=/var/lib/step/db
ProtectHome=true
PrivateTmp=true
PrivateDevices=true
RestrictNamespaces=true
ProtectKernelTunables=true
ProtectControlGroups=true
ProtectKernelModules=true
LockPersonality=true
MemoryDenyWriteExecute=true

[Install]
WantedBy=multi-user.target
```

Save the unit as `/etc/systemd/system/step-ca.service` and enable the service.

```sh
systemd-analyze verify /etc/systemd/system/step-ca.service
systemctl daemon-reload
systemctl enable --now step-ca
systemctl status step-ca
```

If Step CA fails to start with a permission denied error when accessing Azure Key Vault, check whether the `step` user is a member of the `himds` group and whether you've assigned the Crypto User role to the managed identity on the intermediate vault.

If you're curious which other restrictions you can apply to a service, have a look at the output of the following command.

```sh
systemd-analyze security step-ca.service
```

## Requesting a certificate

Once `ca.example.com` resolves to the VM and port 9000 is accessible, we can check whether the CA is up and running. I'm running this from the VM as root so I can use the root certificate directly.

```sh
curl --cacert /etc/step/certs/root_ca.crt https://ca.example.com:9000/health
```

On the machine you want to request a certificate for, install the Step CLI and use the fingerprint you saved when creating the root certificate to [bootstrap the client](https://smallstep.com/docs/step-cli/reference/ca/bootstrap/).

```sh
step ca bootstrap --ca-url https://ca.example.com:9000 \
  --fingerprint "<fingerprint of the new root certificate>"

step ca certificate test.example.com test.crt test.key
step certificate inspect test.crt --short
```

Enter the password for the `admin@example.com` provisioner when prompted. You should now have a private key in `test.key` and a certificate issued by `example.com Intermediate CA` in `test.crt`.

If you've enabled audit logging on the intermediate Key Vault you can also see the `KeySign` operation performed by the managed identity.

## What does this cost?

We'll be making that same call to Azure Key Vault every time we renew the certificate. As I intend to use short lived certificates, I was curious how much this would cost me.

For my calculation I used [$0.15 per 10,000 operations](https://azure.microsoft.com/en-us/pricing/details/key-vault/) for a software protected ECC key. Let's assume we retrieve the public key (`KeyGet`) and sign once (`KeySign`) for every renewal.

If I renew one certificate a day that's 730 operations a year. At $0.15 per 10,000 operations that works out to a little over **one cent a year**.

| How often I renew one certificate | Operations per year | Annual cost (USD) |
| --- | ---: | ---: |
| Once a day | 730 | $0.011 |
| Every hour | 17,520 | $0.26 |
| Every 15 minutes | 70,080 | $1.05 |
| Every 5 minutes | 210,240 | $3.15 |

Even if I had 100 servers each renewing a certificate once a day, I'd spend about $1.10 a year on these Key Vault operations.
