# quant-strategies

A firm's own strategies in one project: each a plain rule with its limits, checked by a contract test, listed in STRATEGIES.md, and served through FirmApp. This is a template pack for [pytemplate-uv](https://github.com/yuxuzi/pytemplate-uv), listed on [pytemplate-hub](https://yuxuzi.github.io/pytemplate-hub/).

**This repository is a generated mirror, so please don't send changes here.** The source is
`src/quant_app_factory/packs/quant-strategies` in
[quant-agent-os](https://github.com/yuxuzi/quant-agent-os), at commit `d0e8b0780707344cdce8d531e2dece051143cb53`.

```bash
uvx pytemplate-uv@latest list-profiles -h yuxuzi/quant-strategies@v2.1.0
uvx pytemplate-uv@latest create my-project -h yuxuzi/quant-strategies@v2.1.0 -p strategy-store -c serve -y
```

`-h` (pytemplate-uv 3.5 or later) reads the commit and digest the hub checked for this tag, and refuses the pack if anything changed.
Generating a project and running its checks runs code, including its dependencies. Read the pack first.
