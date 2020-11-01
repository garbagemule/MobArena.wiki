**Table of Contents**

- [1. Sane Defaults](#1-sane-defaults)
- [2. Permission Groups](#2-permission-groups)
  * [2.1. LuckPerms Example](#21-luckperms-example)
- [3. Arenas](#3-arenas)
  * [3.1. LuckPerms Example](#31-luckperms-example)
- [4. Classes](#4-classes)
  * [4.1. LuckPerms Example](#41-luckperms-example)
- [5. Commands](#5-commands)
  * [5.1. User Commands](#51-user-commands)
  * [5.2. Admin Commands](#52-admin-commands)
  * [5.3. Setup Commands](#53-setup-commands)
  * [5.4. LuckPerms Example](#54-luckperms-example)
- [6. Miscellaneous](#6-miscellaneous)



## 1. Sane Defaults

MobArena uses "sane defaults", which means that it is _permissive_ for usage and _restrictive_ for setup:

- **All players** have access to all arenas and all classes as well as user commands
- **Only ops** have access to admin and setup commands

This means that a permissions plugin is _not_ required for MobArena to work.
If all you want to do is fire up your server, set up an arena, and start playing, you don't need to tinker with permissions.

If, however, you want to limit access to certain arenas or classes, the rest of this page explains how to do so.
Examples are given using the permissions plugin [LuckPerms](https://github.com/lucko/LuckPerms), but all permissions plugins should support this kind of setup.

The next section explains how to set up the permission groups used on the rest of the page.



## 2. Permission Groups

The rest of the page assumes that there are three permission groups:

- A `default` permission group that all players belong to by default. We want this group to have access to only a few arenas and classes.
- A `gladiator` permission group that inherits from `default`. We want this group to have access to additional arenas and classes.
- An `admin` permission group, which we want to allow players to run admin commands like `/ma kick`.

If you don't already have these groups, create them now.


#### 2.1. LuckPerms Example

Use the `/lp creategroup` command to create the `gladiator` and `admin` groups (`default` already exists):

    /lp creategroup gladiator
    /lp creategroup admin

Make the `gladiator` group inherit from `default`:

    /lp group gladiator parent add default

Give the `gladiator` group a higher [weight](https://luckperms.net/wiki/Weight) than the `default` group:

    /lp group gladiator setweight 100

Note that you may need to set a higher weight than 100 if your `default` group has a weight set.



## 3. Arenas

Arena permissions follow the format `mobarena.arenas.<name>`, where `<name>` is the arena name as seen in the config-file.
It is _case-sensitive_, so if you have an arena named `Gauntlet`, the correct permission key will be `mobarena.arenas.Gauntlet`.
If you have an arena named `airstrip`, the correct permission key will be `mobarena.arenas.airstrip`.

Assuming we have arenas `castle`, `jungle`, and `island`:

- The `default` permission group should only have access to the `castle` arena, but _not_ `jungle` and `island`.
- The `gladiator` group should have access to all three arenas.

Because MobArena is _permissive by default_, we don't have to do anything to give `default` access to `castle`.
To prevent the `default` group from using `jungle` and `island`, _revoke_ the permissions from the group.

Because the `gladiator` group inherits from the `default` group, it may be necessary to explicitly _grant_ permission to the `jungle` and `island` arenas.


#### 3.1. LuckPerms Example

Use the `/lp group <group> permission set <perm> <value>` command to revoke and grant permissions to the `default` and `gladiator` groups.

First, revoke permission for the `default` group:

    /lp group default permission set mobarena.arenas.jungle false
    /lp group default permission set mobarena.arenas.island false

Then, grant permission for the `gladiator` group:

    /lp group gladiator permission set mobarena.arenas.jungle true
    /lp group gladiator permission set mobarena.arenas.island true



## 4. Classes

Class permissions follow the format `mobarena.arenas.<name>`, where `<name>` is the class name as seen in the config-file.
It is _case-sensitive_, so if you have a class named `Knight`, the correct permission key will be `mobarena.classes.Knight`.
If you have a class named `dingus`, the correct permission key will be `mobarena.classes.dingus`.

Assuming we have classes `Archer`, `Knight`, and `Tank`:

- The `default` permission group should only have access to the `Archer` and `Tank` classes, but _not_ `Knight`.
- The `gladiator` group should have access to all three classes.

Because MobArena is _permissive by default_, we don't have to do anything to give `default` access to `Archer` and `Tank`.
To prevent the `default` group from using `Knight`, _revoke_ the permissions from the group.


#### 4.1. LuckPerms Example

Use the `/lp group <group> permission set <perm> <value>` command to revoke and grant permissions to the `default` and `gladiator` groups.

First, revoke permission for the `default` group:

    /lp group default permission set mobarena.classes.Knight false

Then, grant permission for the `gladiator` group:

    /lp group gladiator permission set mobarena.classes.Knight true



## 5. Commands

MobArena commands are divided into three different groups: user, admin, and setup.
Each one of these groups have a _parent permission node_ that can be used to control access to the entire command group.


#### 5.1. User Commands

Parent node: `mobarena.use`

| Command          | Permission                |
| ---------------- | ------------------------- |
| `/ma join`       | `mobarena.use.join`       |
| `/ma leave`      | `mobarena.use.leave`      |
| `/ma spec`       | `mobarena.use.spec`       |
| `/ma ready`      | `mobarena.use.ready`      |
| `/ma class`      | `mobarena.use.class`      |
| `/ma arenalist`  | `mobarena.use.arenalist`  |
| `/ma playerlist` | `mobarena.use.playerlist` |
| `/ma notready`   | `mobarena.use.notready`   |


#### 5.2. Admin Commands

Parent node: `mobarena.admin`

| Command       | Permission                 |
| ------------- | -------------------------- |
| `/ma enable`  | - `mobarena.admin.enable`  |
| `/ma disable` | - `mobarena.admin.enable`  |
| `/ma kick`    | - `mobarena.admin.kick`    |
| `/ma restore` | - `mobarena.admin.restore` |
| `/ma force`   | - `mobarena.admin.force`   |


#### 5.3. Setup Commands

Parent node: `mobarena.setup`

| Command                 | Permission                    |
| ----------------------- | ----------------------------- |
| `/ma config`            | `mobarena.setup.config`       |
| `/ma setup`             | `mobarena.setup.setup`        |
| `/ma edit`              | `mobarena.setup.editarena`    |
| `/ma setting`           | `mobarena.setup.setting`      |
| `/ma addarena`          | `mobarena.setup.addarena`     |
| `/ma removearena`       | `mobarena.setup.removearena`  |
| `/ma removespawnpoint`  | `mobarena.setup.spawnpoints`  |
| `/ma removecontainer`   | `mobarena.setup.containers`   |
| `/ma removeleaderboard` | `mobarena.setup.leaderboards` |
| `/ma checkdata`         | `mobarena.setup.checkdata`    |
| `/ma checkspawns`       | `mobarena.setup.checkspawns`  |
| `/ma classchest`        | `mobarena.setup.classchest`   |
| `/ma listclasses`       | `mobarena.setup.classes`      |
| `/ma autogenerate`      | `mobarena.setup.autogenerate` |


#### 5.4. LuckPerms Example

Use the `/lp group <group> permission set <perm> <value>` command to grant permissions to the `admin` group:

    /lp group admin permission set mobarena.admin true`

This allows players in the `admin` permission group to use all admin commands.



## 6. Miscellaneous

Aside from arenas, classes, and commands, MobArena has the following additional permissions:

| Permission                    | Description                     |
| ----------------------------- | ------------------------------- |
| `mobarena.admin.teleport`     | Allows teleporting in arenas    |
| `mobarena.setup.leaderboards` | For setting up [[Leaderboards]] |
