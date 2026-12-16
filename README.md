# unraid-templates

[Unraid Community Applications](https://unraid.net/community/apps) templates for [SolidPing](https://solidping.io), self-hostable uptime monitoring.

- `templates/solidping.xml`: runs `ghcr.io/fclairamb/solidping` on port 4000, data in `/mnt/user/appdata/solidping`, as `nobody:users`.

Nothing to fill in: on first start SolidPing generates the session signing key and a master key (`/data/encryption.key`, in the appdata folder) that encrypts it and every other stored secret. Back up the appdata folder with that file. First login is `admin@solidping.io`, with the random password printed once in the container log (`First login` line), changed on first use.

ICMP (ping) checks may need root: remove `--user 99:100` from Extra Parameters if you use them.

Support: https://github.com/fclairamb/solidping/issues
