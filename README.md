# Auditoria de autenticação em ambientes de laboratório com Kali Linux e Medusa

**Autor:** Vinicius Andrade  
**Instituição:** DIO  
**Data:** [preencher]

## 1 Introdução

A segurança dos mecanismos de autenticação é um aspecto importante da proteção de sistemas e serviços digitais. Senhas fracas, reutilizadas ou previsíveis podem facilitar tentativas indevidas de acesso, especialmente quando os serviços não adotam controles adequados para limitar e monitorar falhas de autenticação.

Este trabalho apresenta o planejamento de um laboratório destinado ao estudo de auditoria de autenticação com o Kali Linux e a ferramenta Medusa. São considerados ambientes de treinamento intencionalmente vulneráveis, como o Metasploitable 2 e o Damn Vulnerable Web Application (DVWA), para abordar conceitos relacionados a tentativas de força bruta, password spraying e medidas de proteção.

A documentação foi elaborada como planejamento. Até o momento, os testes práticos não foram executados, pois o ambiente virtualizado ainda não foi configurado. Dessa forma, não são apresentados resultados ou evidências que não tenham sido efetivamente obtidos.

## 2 Objetivos

### 2.1 Objetivo geral

Estudar os riscos associados a mecanismos de autenticação vulneráveis por meio do planejamento de um laboratório controlado com Kali Linux e Medusa.

### 2.2 Objetivos específicos

- Compreender os conceitos de força bruta e password spraying.
- Conhecer a finalidade da ferramenta Medusa e seus parâmetros básicos.
- Planejar testes controlados em serviços disponibilizados em máquinas virtuais de laboratório.
- Identificar riscos relacionados ao uso de senhas fracas ou reutilizadas.
- Apresentar medidas preventivas para reduzir tentativas indevidas de autenticação.

## 3 Justificativa

A análise de mecanismos de autenticação contribui para compreender como falhas na escolha de senhas e na configuração de serviços podem aumentar o risco de acesso não autorizado. O estudo em um ambiente isolado permite observar esses conceitos sem expor sistemas de produção ou serviços de terceiros.

A utilização de ferramentas de auditoria, quando realizada com autorização e dentro de limites definidos, também auxilia na identificação de controles que precisam ser aprimorados.

## 4 Fundamentação teórica

### 4.1 Ataque de força bruta

A força bruta consiste na realização de tentativas sucessivas de combinações de credenciais até que uma combinação válida seja encontrada. A possibilidade de sucesso pode aumentar quando são utilizadas senhas previsíveis ou quando o serviço não possui mecanismos de limitação, monitoramento e proteção contra tentativas repetidas.

### 4.2 Password spraying

Password spraying é uma técnica na qual uma quantidade reduzida de senhas é testada contra diferentes contas de usuário. Em vez de concentrar muitas tentativas em uma única conta, a abordagem distribui as tentativas entre várias contas. Apesar dessa característica, a atividade pode ser identificada por mecanismos de monitoramento e deve ser estudada somente em ambientes autorizados.

### 4.3 Wordlists

Wordlists são arquivos que reúnem nomes de usuários ou senhas utilizados em avaliações controladas. Neste repositório, os arquivos disponibilizados contêm apenas dados fictícios, destinados à demonstração da organização dos testes.

### 4.4 Ferramentas e ambientes

O Kali Linux é uma distribuição Linux voltada a atividades de segurança da informação. A Medusa é uma ferramenta utilizada em auditorias de autenticação de diferentes serviços. O Metasploitable 2 oferece uma máquina virtual vulnerável para treinamento, enquanto o DVWA é uma aplicação web criada para práticas de segurança em aplicações.

O VirtualBox foi considerado como plataforma de virtualização para a montagem do laboratório.

## 5 Metodologia

O trabalho foi organizado em etapas de planejamento para a montagem de um ambiente virtual isolado. A execução prática permanece pendente.

As etapas previstas são:

1. Preparar uma máquina virtual com Kali Linux.
2. Preparar uma máquina virtual vulnerável, como o Metasploitable 2.
3. Configurar uma rede virtual interna e isolada entre as máquinas.
4. Identificar os serviços disponíveis no ambiente de laboratório.
5. Selecionar um cenário de teste autorizado, como FTP ou SMB.
6. Planejar a utilização da Medusa com listas de credenciais fictícias.
7. Registrar configurações, comandos, resultados observados e evidências reais após a execução.
8. Analisar os riscos identificados e relacioná-los às medidas preventivas.

Todos os testes deverão ocorrer exclusivamente em máquinas próprias ou em ambientes para os quais exista autorização expressa. Não deverão ser utilizadas credenciais reais nem sistemas de terceiros.

## 6 Desenvolvimento

### 6.1 Organização do ambiente

A topologia prevista considera uma rede interna isolada, conectando a máquina Kali Linux à máquina vulnerável. A Medusa será executada a partir do Kali Linux, enquanto os serviços de treinamento serão disponibilizados pela máquina de laboratório.

```text
             Rede interna isolada
                     |
          +----------+----------+
          |                     |
      Kali Linux           Metasploitable 2
          |                     |
        Medusa          Serviços de laboratório
                                |
                              DVWA
```

A configuração deverá impedir a exposição desnecessária dos serviços à internet e às redes de produção.

### 6.2 Planejamento do teste em FTP

O primeiro cenário previsto envolve a avaliação de autenticação em um serviço FTP de laboratório. O comando abaixo é apresentado apenas como referência didática:

```bash
medusa -h 192.168.56.101 -u usuario -P ../wordlists/senhas-exemplo.txt -M ftp
```

O endereço IP é ilustrativo e deverá ser substituído pelo endereço da máquina virtual no ambiente isolado. Os parâmetros e a disponibilidade do módulo devem ser conferidos na versão instalada da Medusa.

O teste ainda não foi executado. Quando realizado, deverão ser registrados a configuração do serviço, o comando utilizado, o resultado observado e as evidências correspondentes.

### 6.3 Planejamento do teste em SMB

O segundo cenário prevê o estudo de password spraying em um serviço SMB, utilizando nomes de usuário e senhas fictícios:

```bash
medusa -h 192.168.56.101 -U ../wordlists/usuarios.txt -P ../wordlists/senhas-exemplo.txt -M smbnt
```

O endereço utilizado é apenas ilustrativo. A execução deverá ocorrer em máquina virtual própria e isolada. A compatibilidade do módulo e os parâmetros devem ser verificados na versão instalada da ferramenta.

O teste também permanece pendente, não havendo resultados práticos a apresentar nesta versão do projeto.

### 6.4 Estudo do ambiente DVWA

O DVWA poderá ser utilizado para observar o comportamento de mecanismos de autenticação em uma aplicação web vulnerável. Para isso, será necessário instalar a aplicação localmente, restringir seu acesso à rede de laboratório e selecionar as configurações adequadas ao exercício.

O procedimento dependerá da versão e da configuração da aplicação. Por esse motivo, não é indicado um comando universal da Medusa para esse cenário. As observações deverão ser registradas somente após a realização do teste.

### 6.5 Registro das atividades

Após a configuração do laboratório e a realização dos testes, cada atividade deverá conter:

- objetivo;
- descrição do ambiente e endereço IP da máquina de laboratório;
- serviço avaliado e módulo utilizado;
- parâmetros e lista fictícia empregada;
- data e horário da execução;
- resultado efetivamente observado;
- capturas de tela ou registros de execução;
- análise do resultado e medidas recomendadas.

Não devem ser incluídos resultados presumidos, senhas verdadeiras, dados pessoais ou informações de sistemas de terceiros.

## 7 Medidas preventivas

A redução dos riscos relacionados a tentativas indevidas de autenticação depende da adoção de controles técnicos e de boas práticas. Entre as medidas recomendadas estão:

- utilizar senhas longas, exclusivas e difíceis de prever;
- habilitar autenticação multifator sempre que disponível;
- limitar tentativas de autenticação e aplicar atrasos progressivos após falhas;
- monitorar registros de autenticação e identificar padrões incomuns;
- configurar alertas para tentativas distribuídas entre várias contas;
- desabilitar serviços que não sejam necessários;
- manter sistemas e serviços atualizados;
- aplicar o princípio do menor privilégio;
- revisar contas inativas e remover acessos desnecessários;
- orientar os usuários a não reutilizar senhas.

A aplicação desses controles deve considerar o risco de bloqueios indevidos e a necessidade de manter os serviços disponíveis.

## 8 Resultados esperados e limitações

Espera-se que a execução futura do laboratório permita compreender o funcionamento de ferramentas de auditoria de autenticação e identificar condições que favorecem tentativas indevidas de acesso. Também se espera relacionar os cenários estudados às medidas de proteção apresentadas neste trabalho.

Entretanto, como o ambiente virtualizado ainda não foi configurado, não existem resultados experimentais ou evidências práticas nesta versão. Os comandos e procedimentos descritos representam planejamento e exemplos didáticos, não a comprovação de testes realizados.

## 9 Conclusão

O desenvolvimento deste projeto permitiu organizar o estudo dos riscos associados a mecanismos de autenticação e planejar um ambiente controlado para a utilização da ferramenta Medusa. Foram apresentados os conceitos de força bruta, password spraying e wordlists, além de cenários de estudo envolvendo FTP, SMB e DVWA.

A documentação também reúne medidas que podem contribuir para reduzir os riscos de acesso não autorizado, como autenticação multifator, limitação de tentativas, monitoramento e uso de senhas exclusivas.

A etapa prática permanece pendente e deverá ser realizada em ambiente virtual isolado. Após sua execução, será possível complementar o trabalho com registros, resultados e evidências obtidos durante os testes.

## Referências

DIGININJA. **Damn Vulnerable Web Application (DVWA)**. GitHub. Disponível em: https://github.com/digininja/DVWA. Acesso em: [preencher].

KALI LINUX. **Documentação do Kali Linux**. Disponível em: https://www.kali.org/docs/. Acesso em: [preencher].

JMK-FOOFUS. **Medusa**. GitHub. Disponível em: https://github.com/jmk-foofus/medusa. Acesso em: [preencher].

OWASP. **Authentication Cheat Sheet**. Disponível em: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html. Acesso em: [preencher].

RAPID7. **Metasploitable 2**. Disponível em: https://docs.rapid7.com/metasploit/metasploitable-2/. Acesso em: [preencher].
