# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Role `mkinitcpio`: Add option `mkinitcpio_force_build` to rebuild the
initramfs even if nothing changed.
- Documentation for the filters `arch_chroot_argv` and `chrooted_path`, which
`ansible-doc` and Ansible Galaxy can parse.
- Configuration for `ansible-lint`.
- Role `openssh_server`: Installs and configures the OpenSSH server, its drop-in
files and host keys. The host key is ECDSA with P-384 by default. Ed25519, RSA and
the hybrid post-quantum types `mldsa44-ed25519` and `mldsa87-p384` are supported
as well.
- Playbook `openssh_server` to run the role of the same name.

### Changed

- **Breaking:** Rename filter `lingfra.system.path_under_chroot` to
`lingfra.system.chrooted_path`. Its behaviour changes as well:
  - With a chroot set, a relative input path raises an error. Before, it was
  joined to the chroot path.
  - It always returns a string. Before, it returned a `Path` object when a chroot
  was set.
  - An empty input path returns `None`.
- **Breaking:** Role `mkinitcpio`: Rename variable `mkinitcpio_chroot_dir` to
`mkinitcpio_chroot_path`.
- **Breaking:** Role `mkinitcpio_sd_tool`: Rename variable
`mkinitcpio_sd_tool_chroot_dir` to `mkinitcpio_sd_tool_chroot_path`.
- Reference Ansible facts through `ansible_facts` in all playbooks, roles and the
documentation. The variables with the `ansible_` prefix are deprecated and will
be removed in ansible-core 2.24.

### Fixed

- Role `mkinitcpio`: Restore `mkinitcpio.conf` inside the chroot if building the
initramfs fails. Before, the file of the running system was overwritten.
- Role `mkinitcpio`: Remove the backup of `mkinitcpio.conf` after a failed build
as well.
- Role `mkinitcpio_sd_tool`: Set `mkinitcpio_sd_tool_changed` to `false` if
nothing changed. Before, it kept the value of an earlier run of the role in the
same playbook run.
- Resolve the findings of `ansible-lint`, except for long lines in the
documentation.
- Role `pacman`: Stop and disable `reflector.timer` after changing
`pacman_reflector` to `false`.
- Role `pacman`: Start `reflector.service` with `become`.
- Add the missing dependencies `ansible.posix` and `community.general` to the
collection.

## [0.1.0]

Initial release of collection. It is a loose mix of roles and playbooks useful
for system administration and provisioning.

- Configure APT sources for Debian based distributions.
- Configure and build the initramfs for Arch Linux based distributions.
- Configure the Pacman package manager.
- Install and remove system packages.
- Configure systemd-network to create VLANs and bridge devives.

[Unreleased]: https://github.com/lingfra/ansible-collection-lingfra-system/compare/v0.1.0..HEAD
[0.1.0]: https://github.com/lingfra/ansible-collection-lingfra-system/releases/tag/v0.1.0
