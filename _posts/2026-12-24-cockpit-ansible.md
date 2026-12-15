---
title: 'Introducing: Ansible in Cockpit'
author: mvo
date: '2026-12-24'
tags: cockpit, ansible, system-roles
slug: cockpit-ansible
category: release
summary: 'Cockpit can now create and execute simple Ansible playbooks'
---

We are happy to announce the first release of the new "Cockpit
Ansible" component!

This plugin is meant to give people a taste of Ansible. Cockpit makes
the first steps with Ansible so easy that you can get something
meaningful done in mere minutes.

Specifically, Cockpit lets you select roles from the [Linux System
Roles](https://linux-system-roles.github.io/) project and guides you
through filling out their parameters.

![The parameters of the "nbde_server" system role](/images/ansible-nbde-server.png)

Hitting "Play" will then make the desired changes.

<video controls>
  <source src="../images/ansible-playbook-run.mp4" type="video/mp4">
</video>

## How it works

If you know Ansible already, you might wonder what is going on
exactly.  The plugin will discover all roles in a given collection
that have a `argument_specs.yml` file. This is the same file that is
used for input validation when the role runs. The plugin will then
construct the right pane according to this specification. It will show
the role description, descriptions for individual parameters, and use
input widgets that are approriate for the declared type of a role
parameter.

Values for the parameters are stored in
`/etc/cockpit/system-roles.json` in our own private format.

During execution, the parameter values are written into a temporary
playbook (with one play per role) and that playbook is then executed
via `ansible-playbook`.  The output is captured with the
`ansible.posix.jsonl` callback module and directly rendered as HTML.

The `ansible-playbook` process runs inside a transient systemd unit
and will keep running even when the Cockpit session is closed or the
browser is reloaded.

## How to get it

The package for the "Cockpit Ansible" plugin is called
`cockpit-system-roles` and version 1 has been relased in our
"main-builds" [COPR
repository](https://copr.fedorainfracloud.org/coprs/g/cockpit/main-builds/),
which has packages for Fedora 44 and Fedora 45.

The "main-builds" COPR follows the "main" branches of all Cockpit
repositories, so you probably don't want to keep it enabled beyond
installing "cockpit-system-roles":

```
# dnf enable @cockpit/main-builds
# dnf install cockpit-system-roles
# dnf disable @cockpit/main-builds
```

There is also a
[upstream](https://github.com/cockpit-project/cockpit-system-roles/releases)
release that you can use to experiment with this plugin on other
distributions.

You can install cockpit-system-roles from the upstream tarball with
commands like this:

```
# cd somewhere
# curl -L https://github.com/cockpit-project/cockpit-system-roles/releases/download/1/cockpit-system-roles-1.tar.xz | tar xJf -
# mkdir -p ~/.local/share/cockpit
# ln -s $PWD/cockpit-system-roles/dist  ~/.local/share/cockpit/system-roles
# cockpit-bridge --packages | grep system-roles
system-roles         Ansible                                  /root/.local/share/cockpit/system-roles
```

Now you can log into Cockpit as root and you should see the "Ansible"
entry in the navigation.

However, you might not see any roles offered in the "Add System Roles"
dialog until you install them and/or adjust Cockpits configuration to
look into the right collection.

For CentOS, the following should work, for example:

```
# dnf install rhel-system-roles
# echo '{ "config": { "collection": "redhat.rhel_system_roles" } }' >/etc/cockpit/system-roles.override.json
# ansible-galaxy collection install ansible.posix
```

## What's next

This is just a first release of the plugin. We are looking for your
feedback. Please [let us
know](https://github.com/cockpit-project/cockpit/discussions) if this
is interesting to you, what you like or not like about the UI and what
you would like to see next.

In the immediate future, `cockpit-system-roles` will be available from
Fedora directly, and then over time from all other distributions that
have Cockpit, Ansible, and Linux System Roles.
