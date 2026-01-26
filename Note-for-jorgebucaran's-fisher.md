If you are still use https://github.com/jorgebucaran/fisher 

Here is some notes:

# Best practise of `~/.config/fish/fish_plugins`

- Never edit `~/.config/fish/fish_plugins` manually
        - `~/.config/fish/fish_plugins` is just a copy of variable `fisher_plugins`
        - Always use `fisher install`/`fisher uninstall`/`fisher update` to manipulate plugins
        - The only usage of `~/.config/fish/fish_plugins` is to track it in dotfile management(e.g. chezmoi)
-
- If you don't track `~/.config/fish/fish_plugins`
        - then never delete `~/.config/fish/fish_variables`
        - If `~/.config/fish/fish_variables` is broken, you will lose `~/.config/fish/fish_plugins`  as well
-
- If you really enjoy editing `~/.config/fish/fish_plugins` directly
  - Make sure `fisher update` immediately
-
