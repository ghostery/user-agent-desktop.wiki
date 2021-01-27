On MacOS 11 mach may fail to check `MACOSX_DEPLOYMENT_TARGET` as it's casted to number instead of string. A fix is update `mozilla-release/python/mozbuild/mozbuild/virtualenv.py` in line `447` and change it to 
```
 sysconfig_target = str(distutils.sysconfig.get_config_var(
                "MACOSX_DEPLOYMENT_TARGET"
            ))
```