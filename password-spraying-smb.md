# Estudo de password spraying em SMB

## 1 Objetivo

Estudar o conceito de password spraying em um serviço SMB de laboratório, utilizando uma pequena lista de usuários e senhas fictícias.

## 2 Exemplo de comando

```bash
medusa -h 192.168.56.101 -U ../wordlists/usuarios.txt -P ../wordlists/senhas-exemplo.txt -M smbnt
```

O endereço IP é ilustrativo. A disponibilidade do módulo e os parâmetros podem variar conforme a versão da Medusa. A atividade deve ser realizada somente em máquina virtual própria e isolada.

## 3 Cuidados durante o estudo

- Utilizar somente listas com credenciais fictícias.
- Não testar contas de terceiros.
- Manter o ambiente isolado.
- Registrar apenas resultados efetivamente observados.

## 4 Situação da atividade

O teste não foi executado. Este documento descreve o planejamento do estudo.
