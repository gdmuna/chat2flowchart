FROM node:22

# install code-server and extension
RUN curl -fsSL https://code-server.dev/install.sh | sh &&\
    code-server --install-extension cloudstudio.live-server &&\
    code-server --install-extension ms-ceintl.vscode-language-pack-zh-hans &&\
    code-server --install-extension cnbcool.cnb-welcome &&\
    code-server --install-extension dracula-theme.theme-dracula &&\
    code-server --install-extension mhutchie.git-graph &&\
    code-server --install-extension eamodio.gitlens &&\
    code-server --install-extension w88975.code-translate &&\
    code-server --install-extension oderwat.indent-rainbow &&\
    code-server --install-extension tencent-cloud.coding-copilot &&\
    code-server --install-extension redhat.vscode-yaml &&\
    code-server --install-extension dbaeumer.vscode-eslint &&\
    code-server --install-extension esbenp.prettier-vscode &&\
    code-server --install-extension christian-kohler.npm-intellisense &&\
    code-server --install-extension Vue.volar &&\
    code-server --install-extension bradlc.vscode-tailwindcss

# 安装 ssh 服务，用于支持 VSCode 客户端通过 Remote-SSH 访问开发环境
RUN apt-get update && \
    apt-get install -y wget unzip lsof nload htop net-tools dnsutils openssh-server jq && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# 生成中文插件必要的配置文件
COPY .ide/create_languagepacks /tmp/create_languagepacks 
RUN chmod +x /tmp/create_languagepacks && \
    /tmp/create_languagepacks && \
    rm -f /tmp/create_languagepacks

# 安装 PNPM 包管理器
RUN npm install -g pnpm

ENV LANG C.UTF-8
ENV LANGUAGE C.UTF-8
