<a id="snap-deprecated"></a>

> **Upstream-only legacy instructions:** Semaphore EX does not publish a Snap package. `snap install semaphore` installs the upstream product, not this fork. Use [EX packages](Package-Installation), [binaries](Binary-Installation), or [containers](Docker-Installation). The commands below apply only to an existing upstream Snap installation.

To install Semaphore via snap, run following command in terminal:

```bash
sudo snap install semaphore
```

Semaphore will be available by URL [http://localhost:3000](http://localhost:3000).&#x20;

But to log in, you should create an admin user. Use the following commands:

```bash
sudo snap stop semaphore

sudo semaphore user add --admin \
--login john \
--name=John \
--email=john1996@gmail.com \
--password=12345

sudo snap start semaphore
```

You can check the status of the Semaphore service using the following command:

```bash
sudo snap services semaphore
```

It should print the following table:

```
Service               Startup  Current  Notes
semaphore.semaphored  enabled  active   -
```

After installation, you can set up Semaphore via [Snap Configuration](https://snapcraft.io/docs/configuration-in-snaps). Use the following command to see your Semaphore configuration:

```bash
sudo snap get semaphore
```

&#x20;List of available options you can find in [Configuration options reference](Configuration#configuration-options).

----
