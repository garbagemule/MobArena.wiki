**On this page:**
* [Placing Arena Signs](#placing-arena-signs)
* [Sign Types](#sign-types)
* [Sign Templates](#sign-templates)
  * [Template Variables](#template-variables)
  * [Template States](#template-states)

Since v0.101, MobArena has native join, leave, and info signs. The signs use the templates stored in the `signs.yml` file in the MobArena plugin folder to display live information about specific arenas, and they recognize some of the different states that an arena can be in.


## Placing Arena Signs

To set up an arena sign, place a sign and use the following format on it:

```
[MA]          <-- Needed by MobArena
<arena>       <-- Name of arena to show information about
<type>        <-- Sign type (join, leave, or info)
<template>    <-- Name of a template defined in signs.yml
```

Once placed, the sign will begin to render the given [template](#sign-templates), and react to players interacting with it based on its [type](#sign-types).

#### Example

For an arena named `jungle`, here's how to set up a `join` sign that uses a template called `welcome`:

![](img/arena-signs/join-sign.jpg)

Because of its [type](#sign-types), it will cause players to join the `jungle` arena when they click on it. What the sign displays depends on how the `welcome` [template](#sign-templates) is defined.


## Sign Types

The third line on an arena sign is the sign _type_. MobArena supports the following three sign types:

- `join` signs cause players to join the arena when clicked.
- `leave` signs cause players to leave the arena when clicked.
- `info` signs are plain signs with no interaction functionality.

Note that all sign types can show the same information. What a sign _does_ when interacted with is defined by its type. What a sign _displays_ is defined by its [template](#sign-templates).


## Sign Templates

The fourth line on an arena sign is the sign _template_. Templates define what the arena signs display. Sign templates are defined in `signs.yml` in this format:

```
some-template:
- 'First line'
- 'Second line'
- 'Third line'
- 'Fourth line'
```

The template name (`some-template` in this case) is what is used on the fourth line when placing an arena sign.

Note that while the predefined templates in `signs.yml` can be changed, it is recommended to just leave them as they are and define new ones if that fit your needs.

Sign templates can resolve a variety of different [variables](#template-variables), and they can display different information in different [states](#template-states). The following sections explain these two concepts and how to apply them.

#### Example

A plain template called `click-me` with just a fixed text, useful for `join` signs (see [Sign Types](#sign-types)):

```
click-me:
- ''
- 'Click me to'
- 'join the arena!'
```

Note how there is an empty line (two single quotes `'`) to align the sign contents vertically. To use the template for a `join` sign for an arena called `jungle`:

![](img/arena-signs/click-me-spec.jpg)

This sign will always show the same two lines on the sign in-game:

![](img/arena-signs/click-me.jpg)

To spice things up, look into [variables](#template-variables) and [states](#template-states).


### Template Variables

Sign templates can resolve the following variables:

- `<arena-name>` - name of the arena
- `<min-players>` - min number of players
- `<max-players>` - max number of players
- `<initial-players>` - number of players when the session started
- `<live-players>` - number of currently live players
- `<dead-players>` - number of players who died
- `<current-wave>` - current wave number
- `<final-wave>` - final wave number
- `<lobby-players>` - number of players in the lobby
- `<ready-players>` - number of players marked as ready in the lobby

Note that some variables only work or make sense in one or two [states](#template-states), and that they might resolve to nonsense values for states they don't support. It should be obvious which states each variable is valid for, but if not, just try them out and see how they work.

#### Example

A template called `progress` that uses two variables to show the wave progression for an arena that has a final wave configured:

    progress:
    - 'Progress'
    - 'Wave: <current-wave>/<final-wave>'

To use the template for an `info` sign for an arena called `jungle`:

![](img/arena-signs/progress-spec.jpg)

During an arena session, the sign might look something like this:

![](img/arena-signs/progress.jpg)


### Template States

It is possible to show different information on the signs depending on the _state_ of an arena. This can be useful for showing session-specific details while the arena is running, but something else entirely when the arena isn't running.

All templates exist in three different states:

- `idle` is when the arena is not running and no players are in the lobby.
- `joining` is when the arena is not running, but there is at least one player in the lobby.
- `running` is when an arena session is currently in progress.

To make a template show different information based on the state, create a new template with the same name as the base template, and append the state suffix, e.g. `-idle`.

#### Example

A template called `survivors` that uses [variables](#template-variables) to show the number of live players, unless the arena is _idle_, in which case it just shows a dash (`-`):

```
survivors:
- 'Survivors'
- '<live-players>/<initial-players>'
survivors-idle:
- 'Survivors'
- '-'
```

To use the template for an `info` sign for an arena called `jungle`:

![](img/arena-signs/survivors-spec.jpg)

During an arena session, the sign might look like this:

![](img/arena-signs/survivors-running.jpg)

When the arena isn't running and no players are in the lobby, it will look like this:

![](img/arena-signs/survivors-idle.jpg)