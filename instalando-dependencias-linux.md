# Instalando Dependências no Linux

## Sumário

- [NVM](#nvm)

## <a id="nvm">NVM</a>

1. Repositório oficial para verificar a última versão: `https://github.com/nvm-sh/nvm/releases`,
2. `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash`,
3. Carregando o NVM no Shell / adicionando-o ao ambiente atual:

```shell
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

---

### ⬅️ [Voltar para "Instalando Dependências no Linux" no README](./README.md#instalando-dependencias-linux)