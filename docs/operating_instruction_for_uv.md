# Operating instruction for uv

## Rules you must follow
Developers can add python modules via `uv add <module name>`. Developer who add python module, you must commit pyproject.toml and uv.lock with your modified python scripts 
```
uv add <module name>
git add pyproject.toml 
git add uv.lock
```

## Rules you can make
Maybe this is temporary rule. If you are project owner and control the modules you use, you can modify the above rules and prohibit `uv add <module name>` command. 