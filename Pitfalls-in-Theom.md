# Potential Pitfalls in Theom

Theom is a flexible, lightweight desktop environment that gives you a lot of control. But with that flexibility come a few things to be aware of. Especially if you like to tinker.

---

## Theom's Philosophy & Trust over the user

To understand these potential pitfalls, it's helpful to know where Theom is coming from.

Theom is built to be:
- **Minimal** - no unnecessary background services or bloat
- **Fast** - runs smoothly even on low-end systems
- **Flexible** - lets you customize just about everything

Out of the box, Theom is designed to work smoothly for new users. No special setup required. But if you dive into its inner workings (for example, by using `theom-config` or editing config files directly), Theom assumes you know what you're doing.

That means:
- There aren’t many "safety nets" to stop you from breaking something
- If you give a setting a wrong value, Theom might not correct it for you
- Some things might stop working if important files or settings are removed

But don’t worry. This doesn’t mean that Theom is fragile. It just means it trusts you.

> If you stick to the settings app and default tools, you’re unlikely to run into problems. But if you go off the trail, make sure you know where you're stepping.
---

## Common Pitfalls

Now that you understand Theom’s philosophy, and the trust it places in the user, let's look at a few common pitfalls that can trip you up if you're not careful.

### 1. Configuration Pitfalls

Yes, even Theom’s configuration files can be a source of trouble if misused!

| Configuration File            | Path                                        | What Can Go Wrong                    |
| ----------------------------- | ------------------------------------------- | ------------------------------------ |
| Theom main config             | `~/.config/theom/config.toml`               | Invalid syntax or values             |
| Keybindings configuration     | `~/.config/theom/keybindings.conf`          | Missing or incorrect key definitions |
| Autostart script (run once)   | `~/.config/theom-autostarts/exec_once.sh`   | Syntax errors, missing packages      |
| Autostart script (run always) | `~/.config/theom-autostarts/exec_always.sh` | Syntax errors, missing packages      |

> Tip: If something stops working after a config change, double-check these files first. A small typo can cause big side effects.

### 2. Theom command Pitfalls

Users will only fall into these pitfalls if they try to tinker with theom commands. Let's go over some commands, that might cause issues if misused.

| Command                                  | Package | What Can Go Wrong                       |
| ---------------------------------------- | ------- | --------------------------------------- |
| theom-config set <table.key> <bad_value> | theom   | Mess up theom main config               |
| tscdctl <any-argument>                   | tscdctl | `tscdctl` can mess up theom system info |

Well, let's conclude it here because I can't think of any more pitfalls in theom.