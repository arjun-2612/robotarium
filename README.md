# robotarium

Collection of robot descriptions for all robots. Contains URDF, MJCF, and USD formats.

```
robotarium/
└── husky-b/
    ├── urdf/
    │   ├── huskyb.urdf
    │   └── assets/
    │       ├── bodyModule.dae
    │       └── ...
    ├── mjcf/
    │   ├── huskyb.xml
    │   ├── scene.xml
    │   └── assets/
    │       ├── bodyModule_0.obj
    │       └── ...
    ├── spot/
    │   └── ...
    └── ...
```

## Generate meshes
```sh
uv run meshify.py meshes
```
