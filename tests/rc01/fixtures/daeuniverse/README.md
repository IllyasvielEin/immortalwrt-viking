Pristine upstream files of daeuniverse/openwrt-packages at commit
`2feceaca37f9f54754a95a574a86220f508854ac` (the pin in `config/rc01/feeds.conf`),
used as preimages for the honk controlled patch and the first-boot contract
tests. They are not built or installed; keep them byte-identical to upstream
and update them together with the feed pin.

- `honk/Makefile`: `git show 2feceaca37:honk/Makefile`
- `honk/files/honk.uci-defaults`: installed upstream as `/etc/uci-defaults/90-honk-autostart`

Both are GPL-3.0 licensed by their authors.
