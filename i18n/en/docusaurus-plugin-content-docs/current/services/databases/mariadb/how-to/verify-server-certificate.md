---
title: "How to verify the server certificate — MariaDB"
sidebar_label: "How to verify the server certificate"
sidebar_position: 6
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# How to verify the server certificate

This guide explains how to get the certificate authority (CA) certificate of a MariaDB cluster and use it so that your clients verify the server they connect to. An encrypted connection without this check protects the traffic, but does not guarantee that you are talking to your cluster.

## Prerequisites

- A **MariaDB** cluster with the **Ready** status in your project
- The right to view this cluster
- For the **API** tab: an API key of the project (read access is enough) and the `HIKUBE_API`, `HIKUBE_API_KEY` and `PROJECT_ID` variables (see [Set up the environment](../../../../api/quick-start.md#environnement)); the example uses `curl` and `jq`

## Steps

### 1. Download the CA certificate

<Tabs groupId="interface">
<TabItem value="console" label="Console" default>

1. Open **DB & Messaging** → **MariaDB**, then open the cluster.
2. In the **Connection** card, the **CA certificate** section shows its expiry date.
3. Click **Download CA certificate**: the file `<name>-ca.crt` is saved.

</TabItem>
<TabItem value="api" label="API">

```bash
curl -sS "$HIKUBE_API/mariadb/v1alpha1/projects/$PROJECT_ID/clusters/demomaria/ca-certificate" \
  -H "X-Hikube-Api-Key: $HIKUBE_API_KEY" | jq -r .pem > demomaria-ca.crt
```

The response holds the certificate in PEM format (`pem`) and, for each certificate, its expiry date (`expiresAt`) and SHA-256 fingerprint (`sha256Fingerprint`). It holds no private key.

</TabItem>
</Tabs>

:::note
Right after the cluster is created, the certificate is not available yet: the console says so, and the API answers `400` with code `110208`. Retry once the cluster has the **Ready** status.
:::

### 2. Configure the client

Give the file as the trusted authority and ask for the CA alone to be verified:

```bash
mysql -h <host> -u <user> -p --ssl-mode=VERIFY_CA --ssl-ca=demomaria-ca.crt
```

The cluster's external address is an IP address, which the server certificate does not name: verify the CA (`verify-ca`), not the host name (`verify-full`).

For the same reason, the `mariadb` client fails on the IP address as soon as it is given a CA certificate: use a client that can verify the CA alone, such as `mysql` (`--ssl-mode=VERIFY_CA`) or connectors offering `sslMode=verify-ca`.

## Renewal

The CA certificate is valid for 3 years and renewed automatically before it expires. Open connections are not affected, but the copy saved by your client stops being accepted on its expiry date.

:::tip
Download the certificate again after it is renewed and before the date shown: the console warns you 14 days before. To automate it, read `expiresAt` in the API response.
:::

## Verification

A certificate that does not match the server makes the connection fail (`certificate verify failed`). A connection that succeeds, or fails only at authentication, confirms that the server was verified.

## Further reading

- [MariaDB concepts](../concepts.md)
- [How to restart a cluster](./restart-cluster.md)
