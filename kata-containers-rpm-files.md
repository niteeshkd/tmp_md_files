```
.
├── etc
│   ├── crio
│   │   └── crio.conf.d
│   │       └── 50-kata
│   └── kata-containers
│       ├── config.d
│       └── configuration.toml
├── usr
│   ├── bin
│   │   ├── containerd-shim-kata-v2
│   │   ├── kata-collect-data.sh
│   │   ├── kata-log-parser
│   │   ├── kata-monitor
│   │   └── kata-runtime
│   ├── lib
│   │   └── systemd
│   │       └── system
│   │           └── kata-osbuilder-generate.service
│   ├── libexec
│   │   └── kata-containers
│   │       ├── VERSION
│   │       ├── agent
│   │       │   └── usr
│   │       │       ├── bin
│   │       │       │   └── kata-agent
│   │       │       └── lib
│   │       │           └── systemd
│   │       │               └── system
│   │       │                   ├── kata-agent.service
│   │       │                   └── kata-containers.target
│   │       └── osbuilder
│   │           ├── dracut
│   │           │   ├── add_libs.sh
│   │           │   └── dracut.conf.d
│   │           │       ├── 05-base.conf
│   │           │       └── 15-dracut.conf
│   │           ├── initrd-builder
│   │           │   ├── README.md
│   │           │   └── initrd_builder.sh
│   │           ├── kata-osbuilder.sh
│   │           ├── nsdax
│   │           ├── rootfs-builder
│   │           │   ├── README.md
│   │           │   ├── cbl-mariner
│   │           │   │   ├── Dockerfile.in
│   │           │   │   ├── config.sh
│   │           │   │   └── rootfs_lib.sh
│   │           │   ├── nvidia
│   │           │   │   ├── nvidia_chroot.sh
│   │           │   │   └── nvidia_rootfs.sh
│   │           │   └── rootfs.sh
│   │           └── scripts
│   │               └── lib.sh
│   └── share
│       ├── bash-completion
│       │   └── completions
│       │       └── kata-runtime
│       ├── doc
│       │   └── kata-containers
│       │       ├── CONTRIBUTING.md
│       │       └── README.md
│       ├── kata-containers
│       │   └── defaults
│       │       └── osc_monitor.cil
│       └── licenses
│           └── kata-containers
│               └── LICENSE
└── var
    └── cache
        └── kata-containers
```