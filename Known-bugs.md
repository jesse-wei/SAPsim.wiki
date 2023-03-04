In testing functions, `helpers.setup_8bit()` or `helpers.setup_4bit()` always needs to be called before `parser.parse_csv(path)`. If it's the other way around, things get messed up.

No idea why this is the case.

This does not affect Lab 4 at all. Just internal testing stuff.