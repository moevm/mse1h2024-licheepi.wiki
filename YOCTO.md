## [Yocto](https://github.com/moevm/mse1h2024-xuantie-yocto.git)
**Yocto** это набор инструментов для создания настраиваемых **GNU-Linux систем**. С помощью него создаются специализированные **дистрибутивы**, оптимизированные для конкретных задач. При сборке работа **Yocto** происходить в специальном **Docker-контейнере** на образе **Ubuntu 20.04** (см. **[Сборка Yocto](https://github.com/moevm/mse1h2024-licheepi/wiki/CI#%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B0-yocto)**)
### Слои
В сборке присутствуют следующие слои:
| Название  | Описание |
| ------------- | ------------- |
| meta-oe  | Дополнительные общие метаданные OE  |
| meta-python  | Рецепты упаковки модулей Python  |
| meta-multimedia | Программное обеспечение, связанное с мультимедиа|
| meta-networking | Сетевое программное обеспечение |
| meta-external-toolchain | Набор инструментов `Sourcery G++` |
| meta-riscv | Общее аппаратное наложение BSP для устройств на базе `RISC-V` |
| meta-gnome | Поддержка `UI GNOME` |
| meta-filesystems | Инструменты для предоставления и работы с дополнительными файловыми системами |
| meta-webserver | Программное обеспечение, связанное с веб-сервером |
| meta-qt5 | Поддержка `qt5` |
| meta-virtualization | Гипервизор, стек инструментов виртуализации и поддержка облака |
### BitBake
Система сборки всех пакетов и слоёв. Он осуществляет сборку дистрибутива для машины `light-lpi4a`.
### NAT
NAT - Network Address Translation. Механизм для преобразования транзитных `IP-адрессов`. Добавлен в сборку и настроен
### SSH
SSH - Secure Shell. Протокол для удалённого управления `ОС` через `TCP-соединение`. Добавлен в сборку и настроен, но не работает, разбираемся...
### Docker
Docker - преогромное обеспеченье для развёртывания и управления приложениями в контейнерах. При добавлении **Docker**\`а в сборку возникает ошибка при компилляции **[opencontainers/runc](https://github.com/opencontainers/runc)**, часть слоя **[meta-virtualization](https://git.yoctoproject.org/meta-virtualization/log/?h=langdale)**. Кросскомпилятор для **golang** не видит/определяет часть переменных окружения. Все попытки решения проблемы в рамках **yocto** не увенчались успехом. Требуется работа с кодом самого кросскомпилятора. На данный момент **Docker** отсутствует в сборке.
#### Лог ошибки
```
...
HASH[build github.com/opencontainers/runc/libcontainer/nsenter]: "trimpath\n"  
HASH[build github.com/opencontainers/runc/libcontainer/nsenter]: "cgo \"cgo version go1.19\"\n"  
HASH[build github.com/opencontainers/runc/libcontainer/nsenter]: "CC=[] [] [] []\n"  
HASH /home/ubuntu/workdir/xuantie-yocto/thead-build/light-fm/tmp-glibc/work/riscv64-oe-linux/runc-opencontainers/1.1.3+gitAUTOINC+1e7bb5b773-r0/recipe-sysroot/usr/lib/go/src/time/sys_unix.go: 0155dac3f3daa328a5000f7eae212ec89dcabe48ebd222766e1b5859d8f138b8  
HASH[build time]: "file sys_unix.go AVXaw_PaoyilAA9-riEu\n"  
panic: runtime error: index out of range [0] with length 0

goroutine 1604 [running]:
cmd/go/internal/work.(*Builder).buildActionID(0xc0000034a0, 0xc000d7f400)
	/home/ubuntu/workdir/xuantie-yocto/thead-build/light-fm/tmp-glibc/work/x86_64-linux/go-cross-riscv64/1.19-r0/recipe-sysroot-native/usr/lib/riscv64-oe-linux/go/src/cmd/go/internal/work/exec.go:281 +0x2425
cmd/go/internal/work.(*Builder).build(0xc0000034a0, {0xc000028220?, 0x0?}, 0xc000d7f400)
	/home/ubuntu/workdir/xuantie-yocto/thead-build/light-fm/tmp-glibc/work/x86_64-linux/go-cross-riscv64/1.19-r0/recipe-sysroot-native/usr/lib/riscv64-oe-linux/go/src/cmd/go/internal/work/exec.go:478 +0x199
cmd/go/internal/work.(*Builder).Do.func2({0xb2e4f0, 0xc000028220}, 0xc000d7f400)
	/home/ubuntu/workdir/xuantie-yocto/thead-build/light-fm/tmp-glibc/work/x86_64-linux/go-cross-riscv64/1.19-r0/recipe-sysroot-native/usr/lib/riscv64-oe-linux/go/src/cmd/go/internal/work/exec.go:139 +0x5fc
cmd/go/internal/work.(*Builder).Do.func3()
	/home/ubuntu/workdir/xuantie-yocto/thead-build/light-fm/tmp-glibc/work/x86_64-linux/go-cross-riscv64/1.19-r0/recipe-sysroot-native/usr/lib/riscv64-oe-linux/go/src/cmd/go/internal/work/exec.go:201 +0xb9
created by cmd/go/internal/work.(*Builder).Do
	/home/ubuntu/workdir/xuantie-yocto/thead-build/light-fm/tmp-glibc/work/x86_64-linux/go-cross-riscv64/1.19-r0/recipe-sysroot-native/usr/lib/riscv64-oe-linux/go/src/cmd/go/internal/work/exec.go:187 +0x3f5
make: *** [Makefile:41: static] Error 2
ERROR: oe_runmake failed
WARNING: exit code 1 from a shell command.
```