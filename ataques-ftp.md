# Estudo de auditoria de autenticação em FTP

## 1 Objetivo

Compreender como a ferramenta Medusa pode ser empregada na avaliação controlada da autenticação de um serviço FTP em uma máquina virtual de laboratório.

## 2 Exemplo de comando

```bash
medusa -h 192.168.56.101 -u usuario -P ../wordlists/senhas-exemplo.txt -M ftp
```

O endereço IP apresentado é ilustrativo. O comando deve ser utilizado somente em um serviço FTP de laboratório, próprio ou expressamente autorizado. A disponibilidade do módulo e seus parâmetros devem ser conferidos na versão instalada da Medusa.

## 3 Registro da atividade

Após a execução, deverão ser registrados o ambiente, a configuração do serviço, o comando efetivamente utilizado, o resultado observado e as evidências correspondentes. Não devem ser incluídas credenciais verdadeiras nem resultados presumidos.

## 4 Situação da atividade

O teste não foi executado. O conteúdo tem finalidade de planejamento e estudo.
