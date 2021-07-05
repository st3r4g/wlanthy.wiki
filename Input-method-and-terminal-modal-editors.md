[foot] (terminal emulator) supports escape codes to activate/deactivate the input method.

A modal editor can be configured to send these escape codes on enter/leave insert mode, making the input method usable without needing extra code in the editor to support it.

**Neovim** configuration:
```
autocmd InsertEnter * call chansend(v:stderr, "\e[?737769h")
autocmd InsertLeave * call chansend(v:stderr, "\e[?737769l")
```

**Kakoune** configuration:
```
hook global ModeChange push:.*:insert 'eval %sh{ /bin/echo -ne "\e[?737769h" > /proc/$kak_client_pid/fd/2 }'
hook global ModeChange pop:insert:.* 'eval %sh{ /bin/echo -ne "\e[?737769l" > /proc/$kak_client_pid/fd/2 }'
```

[foot]: https://codeberg.org/dnkl/foot