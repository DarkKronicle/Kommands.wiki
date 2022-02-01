the `execute` field accepts a string and then executes a [Konstruct](https://darkkronicle.github.io/Konstruct/) expression. Look at [the Konstruct quickstart](https://darkkronicle.github.io/Konstruct/quickstart.html) if unfamiliar with the syntax.

## Functions

Functions that can be called within script are:

- `toChat(<message>)`: Adds a message directly to chat (does not send it!). Formatting codes are allowed.
- `toCommand(<message>)`: Executes a message and sends it to the server. (Could technically be recursive, prepend with `server:` to force Kommands to skip it)
- `toActionBar(<message>)`: Sends a message to the action bar. Formatting codes are allowed.

### Example Chat Usage

```
execute = "toChat('§7' + expression + ' = ' + calc(expression))"
```

## Variables

Variables that you have access to:

- `x`: Player x value
- `y`: Player y value
- `z`: Player z value