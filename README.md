# Infraestrutura como Código: usuários, grupos e permissões no Linux

Script em Bash utilizado em aula (projeto DIO) para automatizar a preparação de um servidor Linux: criação de diretórios, grupos, usuários e permissões.

## O que o script faz

1. Cria os diretórios `/publico`, `/adm`, `/ven` e `/sec`.
2. Cria os grupos `GRP_ADM`, `GRP_VEN` e `GRP_SEC`.
3. Cria nove usuários, com diretório home, shell Bash e senha inicial.
4. Define o grupo dono e as permissões de cada diretório.

## Usuários e grupos

| Grupo | Usuários |
|---|---|
| `GRP_ADM` | carlos, maria, joao |
| `GRP_VEN` | debora, sebastiana, roberto |
| `GRP_SEC` | josefina, amanda, rogerio |

## Permissões

| Diretório | Dono:Grupo | Modo | Acesso |
|---|---|---|---|
| `/adm` | `root:GRP_ADM` | `770` | root e membros de `GRP_ADM` |
| `/ven` | `root:GRP_VEN` | `770` | root e membros de `GRP_VEN` |
| `/sec` | `root:GRP_SEC` | `770` | root e membros de `GRP_SEC` |
| `/publico` | `root:root` (se criado pelo script) | `777` | todos os usuários |

## Pré-requisitos

- Distribuição Linux com `bash`, `useradd`, `groupadd` e `openssl`
- Privilégios de root

## Como executar

```bash
git clone https://github.com/joaotorresanTI/projeto-dio-infraestrutura-como-codigo.git
cd projeto-dio-infraestrutura-como-codigo
chmod +x script.sh
sudo ./script.sh
```

## Como conferir o resultado

```bash
ls -ld /publico /adm /ven /sec
getent group GRP_ADM GRP_VEN GRP_SEC
id carlos
```

## Atenção

- **Use apenas em ambiente de laboratório.** A senha inicial `Senha123` é igual para todos e está visível no código.
- Para obrigar a troca de senha no primeiro acesso, execute `sudo passwd -e <usuario>`.
- O script foi feito para uma máquina limpa. Em uma segunda execução, `groupadd` e `useradd` retornam erro porque os grupos e usuários já existem.
- A permissão `777` em `/publico` permite que qualquer usuário crie, renomeie e apague arquivos, inclusive os de outras pessoas.

## Possíveis melhorias

- Usar `chmod 2770` nos diretórios dos setores, para que novos arquivos herdem o grupo do diretório.
- Usar `chmod 1777` em `/publico`, para impedir que um usuário apague arquivos de outro.
- Verificar se grupos e usuários já existem antes de criá-los.

## Autor

[João Vitor Torresan Encarnação](https://github.com/joaotorresanTI)
