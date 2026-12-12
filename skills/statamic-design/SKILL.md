---
name: Statamic (Antlers or Blade) design rules
description: Statamic (Antlers or Blade) design edit rules. Use when editing Statamic source from Design Mode or for design changes in that stack.
trigger: manual
---
# Statamic (Antlers or Blade): Design Mode edit rules

Statamic on Laravel. Views are Antlers (.antlers.html) or Blade in resources/views; partials in resources/views/partials, used with {{ partial:name }}.
Change classes in the markup; keep Antlers tags ({{ collection:... }}, {{ if }}) and Blade directives intact.
Entries, globals and navigation live in content/ as flat files edited through the Control Panel: change them there, not in templates.
