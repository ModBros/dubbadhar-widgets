# Working on this widget pack

This is a widget pack for [MoBro](https://mobro.app): React widgets that MoBro shows on dashboards. Developer
documentation is at [developer.mobro.app](https://developer.mobro.app).

## Layout

- `mobro-widget-pack-config.json`: name, display name and other info of the widget pack. `name` may only contain
  letters, numbers, `_` and `-`.
- `src/widgets/<widget>/mobro-widget-config.json`: one per widget. MoBro finds widgets by this file name. It names the
  widget file (`filename`, `widget.tsx` if not set) and icon (`icon`) next to it, and lists the config fields users set
  in the builder (`config`) and how they are arranged (`layout`).
- The widget file default exports a React component. It reads the values of its config fields with the hooks of
  `@modbros/dashboard-sdk`.

## Validate every change

Run the validation after changing a config, and fix every error before you are done:

```sh
npx dashboard-cli validate widget-pack            # this widget pack: its config and every widget config
npx dashboard-cli validate widget <file>          # one widget config
npx dashboard-cli validate dashboard <file>       # a dashboard, with the data of its items against the widgets
```

The output is JSON when it isn't printed to a terminal (`--format json|text` sets it). Every issue has a stable `code`,
a JSON Pointer `path`, `line`, `column`, a `message` and often `expected`, `received` and a `hint`. The exit code is `0`
if everything is valid, `1` if there are errors and `2` for wrong arguments or files that can't be read. Warnings don't
fail the validation, `--strict` turns them into errors. The issue codes are listed in the README of
`@modbros/dashboard-cli`.

`dev` and `bundle` run the same validation and stop on errors.

## Generate configs and dashboards

```sh
npx dashboard-cli schema widget                   # JSON Schema of widget configs (also: widget-pack, dashboard)
npx dashboard-cli describe-widget @<pack>/<widget> # the fields of a widget and data for a dashboard item that passes
npx dashboard-cli guide dashboard                 # how to generate dashboards: layout, groups, pages, navigation
```

- Generate configs against the JSON Schema, then validate them: the validation also checks rules the schema can't
  express, like unique field names, default values that are one of the options or within `min`/`max`, and layout
  entries that name a field of the config.
- A dashboard item shows a widget with `"type": "widget"` and `"subtype": "@<pack>/<widget>"`. Its `data` holds the
  values of the widget's fields by their `name`, a repeater's value is a list of objects with the values of its fields.
  Every value is optional, the default value applies while it isn't set. Start from the `data` of `describe-widget`.
- Read `guide dashboard` before generating a dashboard. A dashboard can have pages (`pages`, one shown at a time)
  besides its default page, switched by items with the app actions `mobro:switch-page` and `mobro:cycle-pages`.
- The widgets of this widget pack are found when you run the commands in this directory. Pass other widget packs with
  `--widget-pack <dir>`, or let a running MoBro answer for the widgets installed there.

## Scripts

`dev` rebuilds the widget pack in MoBro on every change, `validate` validates it, `typecheck`, `lint` and `format`
check the code.
