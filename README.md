# net42

Etaoin's ansible config of dn42.

Technical details:
- We use Linux's network namespace to isolate the network of dn42.
  This netns called `ns42` has only dn42-related network adaptors,
  so that clearnet traffic will not be accidentally forwarded.
- [wg-netns](https://github.com/dadevel/wg-netns) handles the creation
  of the namespace and also creating all wireguard links.
- You can mount podman containers into this netns. For example,
  babeld is mounted into it as a [container](https://github.com/EtaoinWu/babeld-docker).
- You can also use systemd to mount services into this netns. In
  this config, bird is mounted this way.

## Usage

Assume you have `pixi`. Run the following to install dependencies:

```bash
pixi install
```

Come up with an `inventory.yml`; an example file is provided.
You can then use Ansible to deploy.

```bash
# install dependencies on the nodes
ansible-playbook -i inventory.yml baseline.yml

# deploy and run the services
ansible-playbook -i inventory.yml site.yml
```

Add `--fork=N` to the ansible commands if they are slow.

## License

This project is licensed under BSD-4; see the [LICENSE](./LICENSE) file for details.
