---
title: "Connect MongoDB Atlas"
date: 2026-11-29
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Allow the EC2 address

1. In MongoDB Atlas **Network Access**, add the EC2 Elastic IP as a `/32` entry. Avoid `0.0.0.0/0`.
2. Use the Atlas SRV connection string with TLS and the `proshop` database. Keep the actual URI and password private:

```text
MONGO_URI=mongodb+srv://<user>:<password>@<cluster>/<database>?retryWrites=true&w=majority
```

3. Set the value in the backend environment file on EC2, restrict file permissions, and restart the PM2 process. Never commit the environment file.
4. Check backend logs and confirm the application can read/write its collections.

The Compass image below documents the collections visible in the supplied local-development evidence. It does not by itself prove a connection to the deployed Atlas cluster.

{{< asset-image src="images/proshop/mongo-compass.png" alt="MongoDB Compass collections" >}}


## Live MongoDB Atlas Network Access Evidence

{{< asset-image src="images/proshop/aws-atlas-ip.jpg" alt="MongoDB Atlas IP Access List allowing EC2 IP" >}}
