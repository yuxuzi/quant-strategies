# quant-strategies

A firm's own strategies in one project: each a plain rule with its limits, checked by a contract test, listed in STRATEGIES.md, and served through FirmApp. This is a template pack for [pytemplate-uv](https://github.com/yuxuzi/pytemplate-uv), listed on [pytemplate-hub](https://yuxuzi.github.io/pytemplate-hub/).

**This repository is a generated mirror, so please don't send changes here.** The source is
`src/quant_app_factory/packs/quant-strategies` in
[quant-agent-os](https://github.com/yuxuzi/quant-agent-os), at commit `6164d0fe6747e77f33af4162cb9b23e6d847cdaf`.

```bash
uvx pytemplate-uv@latest list-profiles -h yuxuzi/quant-strategies@v2.0.0
uvx pytemplate-uv@latest create my-project -h yuxuzi/quant-strategies@v2.0.0 -p strategy-store -y
```

`-h` (pytemplate-uv 3.5 or later) reads the commit and digest the hub checked for this tag, and refuses the pack if anything changed.
Generating a project and running its checks runs code, including its dependencies. Read the pack first.
