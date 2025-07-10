# Docker 加速方案

## Docker Hub 镜像

参考如下链接

https://docker.tbedu.top/

https://docker.xuanyuan.me/

主要手段是修改 `daemon.json` 根据使用条件判断其位置，一般在 `/etc/docker` 或 Docker Desktop 的设置项中

## 构建时

### 在 `Dockerfile` 显式声明源

[这个项目的本地构建配置](https://github.com/ZXGU183/biliup/blob/master/DockerfileLocal)中注释提供的选项有APT、NPM、PyPI和Github加速的写法供参考