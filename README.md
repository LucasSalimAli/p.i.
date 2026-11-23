<p align=center>
<strong>CENTRO PAULA SOUZA<br>FACULDADE DE TECNOLOGIA DE JAHU</strong><br>
CURSO DE TECNOLOGIA EM DESENVOLVIMENTO DE SOFTWARE MULTIPLATAFORMA
</p>

<p align=left style=font-size:28px> <strong> <em> Documentação do PI - S.O.H.L.O. </em> </strong> </p>

**S.O.H.L.O. - Sistema Operacional Húmus para Logística e Organização**<br>
Documento da Aplicação Web · Jahu, SP · 2º semestre/2026

<details>
<summary><strong>Sumário</strong></summary>

- [1. Introdução](#1-introdução)
- [2. Documento de Requisitos](#2-requisitos)
- [3. Regras de Negócio](#3-regras-de-negocios)
- [4. Estudo de Viabilidade](#4-estudo-de-viabilidade)
- [5. Design](#5-design)
- [6. Protótipo](#6-protótipo)
- [7. Aplicação](#7-aplicação)
- [8. Banco de Dados](#8-banco-de-dados)
- [9. Considerações Finais](#9-considerações-finais)
- [Referências Bibliográficas](#referências-bibliográficas)

</details>

Para cada semestre, do 1º ao 6º, iremos utilizar este template para documentar o PI - incrementalmente.

# 1-Introdução
O Maior problema que a Húmus-Compostagem enfrenta agora é a falta de um sistema para o auxílio organizacional. Atualmente a Húmus sofre com problemas para organizar as coletas de resíduos (confirmação de presença no dia da coleta) e gerenciamento financeiro.

## 1.1-Objetivos

### 1.1.1-Objetivo Geral
O Objetivo é a criação de um sistema para a empresa Húmus-Compostagem, de forma que, com isso, a empresa consiga um melhor gerenciamento de tempo e recursos, além de automatizar tarefas repetitivas e demoradas. Com, no futuro, um sistema completo integrando empresa e clientes.

### 1.1.2-Objetivos Específicos
O objetivo desse P.I. do Segundo Semestre é a implementação de um BackEnd para a aplicação, e a integração com o banco de dados (server-side). Além de trabalhar a responsividade do sistema para diversas telas, e otimizar o layout e código. Especificamente, iremos começar a parte de Logística da

# 2-Requisitos
Um documento de requisitos é a parte da documentação onde se esclarece o que o sistema deve ou não fazer: suas funcionalidades, comportamentos e restrições. Os requisitos são "instruções" claras, consistentes e não podem ser ambíguas. Dessa forma, garante-se o pleno entendimento do que o cliente espera que seja desenvolvido.

## 2.1-Requisitos Funcionais

### RF 01 - Cadastrar Usuário
O sistema deve permitir o cadastro de usuários categorizados em 4 tipos:

#### 01 - Cadastrar Funcionário
Dados cadastrais necessários:
- Nome.
- CPF.
- Foto.
- Telefone de Contato.
- E-mail.
- Senha.
- Cargo.
- Endereço (Estado, Cidade, CEP, Rua, Bairro, Número, Complemento, Ponto de Referência).

#### 02 - Cadastrar Cliente Pessoa Física
Dados cadastrais necessários:
- Nome.
- CPF.
- Foto.
- E-mail.
- Telefone de Contato.
- Senha.
- Plano Escolhido.
- Dia Escolhido para Coleta.
- Endereço (Estado, Cidade, CEP, Rua, Bairro, Número, Complemento, Ponto de Referência).

#### 03 - Cadastrar Cliente Pessoa Jurídica
Dados cadastrais necessários:
- Razão Social.
- Nome Fantasia.
- Foto/Logo.
- CNPJ.
- Inscrição Estadual.
- E-mail.
- Telefone de Contato.
- Descrição da Empresa.
- Tipo de Unidade (Matriz / Filial).
- Empresa Matriz (obrigatório apenas caso o Tipo de Unidade seja "Filial").
- Endereço (Estado, Cidade, CEP, Rua, Bairro, Número, Complemento, Ponto de Referência).

> *Nota: o usuário do tipo Administrador Root não possui tela de cadastro no sistema, sendo criado diretamente via banco de dados.*

### RF 02 - Realizar Login no Sistema
O sistema deverá permitir o login dos usuários cadastrados e barrar o acesso de usuários NÃO cadastrados.

Dados necessários:
- CPF / CNPJ ou E-mail.
- Senha.

### RF 03 - Editar Perfil
O sistema deverá permitir ao usuário a alteração de dados de seu perfil.

#### Para Pessoas (Funcionários e Cliente PF)
- Nome.
- Foto.
- Telefone.
- Endereço.
- E-mail.
- Senha.

#### Para Empresas (Cliente PJ)
- Nome Fantasia.
- Foto/Logo.
- Telefone.
- Endereço.
- E-mail.
- Senha.

#### Campos Bloqueados (Somente Leitura)
- CPF/CNPJ.
- Inscrição Estadual.
- Plano Contratado.
- Razão Social.

### RF 04 - Apagar Usuários
O administrador poderá apagar usuários do sistema, caso o cliente tenha cancelado o contrato ou o funcionário seja desligado.<br>
O sistema deverá marcar como inativados os usuários desligados, para preservar a informação.

### RF 05 - Agenda
O sistema deverá criar uma visualização em agenda para informar ao usuário os dias de coleta e em quais clientes a coleta está agendada para o respectivo dia.

**Deve conter:**
- Calendário.
- Dia Atual.
- Dias Coletados.
- Dias Cancelados (quando o cliente cancela a coleta).
- Dias Faltados (quando marca a coleta e não comparece).
- Clientes agendados para o dia.

### RF 06 - Permitir Alteração de Valores dos Planos
O sistema deve permitir a alteração do preço dos planos disponíveis:
- Anual Semanal.
- Anual Quinzenal.
- Mensal Semanal.
- Mensal Quinzenal.

**Nota: para Clientes PJ, deverá ser possível mudar o valor dos planos mediante aprovação das empresas contratantes.**

### RF 07 - Permitir Alteração de Valores dos Perfis
O sistema deverá permitir a alteração dos valores dos Perfis de Acesso:
- Permissões.
- Nome.
- Descrição.

### RF 08 - Recuperar Senha
- O sistema deverá permitir registrar outra senha caso o usuário esqueça a atual.
- Deverá ser enviada uma confirmação por e-mail para confirmar que é o usuário.
- A senha não poderá ser a mesma da anterior.

### RF 09 - Criar Histórico Imutável do Sistema

#### O sistema deverá registrar, de forma imutável, toda e qualquer alteração no sistema, com informações de:
- Data e Hora.
- Registro da Alteração (Descrição).
- O que foi Alterado.
- Valor Antigo.
- Valor Novo.
- Quem realizou a Alteração (Nome do funcionário e Cargo).

#### O sistema poderá filtrar as informações por categorias, dependendo da seleção do usuário:
- TimeStamps (Hoje, Esta Semana, Este Mês, Este Ano, 5 Anos, Total).

**NOTA - Como o histórico será compartilhado com a parte de Logística, informações serão adicionadas posteriormente.**

### RF 10 - Visualizar Contas da Empresa (apenas se der tempo)
O sistema deverá manter controle sobre as contas da empresa, permitindo o cadastro de cada uma.

O sistema deverá informar ao usuário:
- Número de Contas Pagas.
- Número de Contas Abertas.
- Número de Contas Vencidas.
- Nome da Conta.
- Status (pago, a pagar, atrasada).
- Data de Pagamento.
- Data de Vencimento (se houver).
- Comprovante (caso não esteja anexado, mostrar botão de Anexar. Caso anexado, mostrar botão de Visualizar e Editar).
- Valor da Conta.

### RF 11 - Pesquisar
O sistema deverá conter uma caixa de pesquisa, que permitirá vasculhar o sistema inteiro para mostrar a informação.<br>
Durante a pesquisa, a página principal será substituída por uma tabela que informará o resultado, fugindo de todas as tabelas predefinidas pelas páginas.

### RF 12 - Alterar Informações da Tabela
O sistema deverá permitir a alteração de dados das tabelas.<br>
Um botão de edição deverá estar presente em todas as tabelas que podem receber edição.<br>
Um menu com botões de função (adicionar, remover, editar, salvar) deverá aparecer.

### RF 13 - Gerar Notificações
O sistema deverá gerar notificações para os usuários.

As notificações deverão constar no sistema:
- Nome.
- Data de Criação.
- Origem.
- Conteúdo.
- Check (foi lida ou não).

**A geração poderá ser feita de forma manual (pelas páginas) ou automatizada pelo sistema (implementação futura).**

## 2.2-Requisitos Não Funcionais

### RNF 01 - Desempenho do Sistema
O sistema deve carregar as páginas, dashboards e resultados de buscas em no máximo 2 segundos para conexões padrão de internet.

### RNF 02 - Usabilidade
A interface deve ser intuitiva, seguindo o design pré-estabelecido e aprovado pelo cliente.<br>
As funções devem poder ser acessadas com média de 3 cliques.

### RNF 03 - Acessibilidade
O sistema deve ser acessível para todos os tipos de usuário.

**Deve conter:**
- Navegação por Teclado.
- Modo de Daltonismo.
- Fontes Legíveis e de Bom Tamanho.

### RNF 04 - Temas
O sistema deve oferecer suporte a dois temas:
- Modo Claro.
- Modo Escuro.

A alteração deverá ser feita de forma manual.

### RNF 05 - Responsividade
A interface do sistema deve ser responsiva, adaptando-se automaticamente a diferentes resoluções de tela (monitores de desktop, notebooks e tablets).

### RNF 06 - Segurança
Todas as senhas **DEVEM** ser criptografadas antes de serem enviadas ao banco de dados.<br>
O sistema **DEVE** utilizar o protocolo HTTPS.

### RNF 07 - Atualização de Dados com Botão Refresh
O sistema não deve recarregar a página inteira ao atualizar informações; as tabelas, filtros e dashboards devem atualizar seus dados via requisições assíncronas ao clicar no botão "Refresh".

### RNF 08 - Preferências do Usuário
O sistema deve armazenar no perfil as preferências do usuário, como:
- Tema.
- Layout da Página de Dashboards.

## 2.3-Histórias dos Usuários

### HU 01 – Cadastrar Funcionário
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Cadastrar funcionários ao sistema – Para que – Possa otimizar a gestão de recursos e tarefas da empresa.

### HU 02 – Entrar no Sistema
Como – Funcionário da Húmus – Quero poder – Entrar no Sistema S.O.H.L.O. de forma rápida e segura – Para que – Possa utilizar o sistema sem preocupações.

### HU 03 – Editar Perfil
Como – Usuário do Sistema S.O.H.L.O. – Quero poder – Editar as informações do meu perfil – Para que – Possa sempre manter os dados atualizados e corrigir possíveis erros ao me cadastrar.

### HU 04 – Fluxo de Caixa
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Visualizar o fluxo de caixa da empresa – Para que – Possa manter controle sobre os gastos e o lucro da empresa.

### HU 05 – Alterar Preços
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Alterar os preços dos planos, produtos e multas – Para que – Consiga manter a empresa funcionando.

### HU 06 – Visualizar Receita
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Visualizar quais clientes estão em débito, quais pagaram e quais estão de forma atrasada – Para que – Possa manter um controle sobre meu fluxo de caixa e o lucro da empresa.

### HU 07 – Visualizar Gráficos
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Visualizar gráficos sobre meu sistema financeiro – Para que – Possa conferir as informações de forma rápida e visual, sem ter que analisar tabelas.

### HU 08 – Relatório Diário
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Visualizar um resumo sobre o dia de hoje – Para que – Quando estiver com pressa, possa conferir os resultados que a empresa gerou hoje.

### HU 09 – Visualizar Histórico
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Ter um histórico completo e imutável do sistema – Para que – Possa saber sobre qualquer alteração feita no sistema.

### HU 10 – Visualizar Contas
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Visualizar as contas da empresa – Para que – Possa saber o estado delas.

### HU 11 – Pesquisar
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Usar uma barra de pesquisa – Para que – Possa pesquisar qualquer informação no sistema de forma rápida e fácil.

### HU 12 – Simular Alterações de Preços
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Simular a alteração dos preços antes de realmente mudá-los – Para que – Possa saber se a mudança será benéfica ou maléfica para a empresa.

### HU 13 – Alterar Informações
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Alterar as informações do sistema – Para que – Possa adicionar, corrigir ou deletar de forma manual novos dados ao sistema.

### HU 14 – Notificar
Como – Administrador do Sistema S.O.H.L.O. – Quero poder – Receber notificações do sistema – Para que – Possa ser alertado sobre qualquer informação importante que o sistema está avaliando.

## 2.4-Diagramas de Casos de Uso

### Acesso ao Sistema

#### UC 01 - Realizar login
**Resumo.** O visitante informa CPF/CNPJ ou e-mail e a senha para entrar no sistema. Quem não está cadastrado, ou está inativo, não entra.  
**Ator:** Visitante  
**Pré-condições:** ter cadastro ativo.  
**Regras:** RN21–23  
<br><br>

**Fluxo principal:**

1. O visitante abre a tela de login.
2. Informa CPF/CNPJ ou e-mail e a senha.
3. O sistema confere as credenciais.
4. O sistema autentica o usuário e abre a página inicial conforme o seu perfil.

**Fluxos alternativos:**

- A1. Credenciais inválidas: o sistema exibe uma mensagem genérica, sem dizer se errou o usuário ou a senha, e mantém a tela de login.
- A2. Usuário inativo: o acesso é negado.
- A3. Usuário não cadastrado: o acesso é negado, com a mesma mensagem genérica.

#### UC 02 - Realizar cadastro
**Resumo.** O visitante se cadastra sozinho pelo site, como pessoa física ou empresa, escolhendo o plano e o dia de coleta.  
**Ator:** Visitante  
**Regras:** RF 01, RN01–10  
<br><br>

**Fluxo principal:**

1. O visitante abre a página de cadastro correspondente de pessoa física ou jurídica.
2. O sistema exibe o formulário correspondente (RF 01).
3. O visitante preenche os dados.
4. O sistema valida os dados.
5. O sistema criptografa a senha e salva o cliente.
6. O sistema confirma o cadastro e leva o cliente ao login.

**Fluxos alternativos:**

- A1. Dados inválidos (CPF/CNPJ, e-mail repetido, foto fora do formato, senha fora do padrão): o sistema informa o erro e mantém o formulário preenchido.
- A2. O visitante abandona o formulário: nada é salvo.

#### UC 03 - Redefinir senha
**Resumo.** O visitante que esqueceu a senha pede um link por e-mail e define uma nova senha, diferente da anterior.  
**Ator:** Visitante.  
**Pré-condições:** ter cadastro ativo, com e-mail.  
**Regras:** RF 08, RN10, RN60–63  
<br><br>

**Fluxo principal:**

1. O Visitante escolhe “Esqueci minha senha”.
2. O Visitante informa o e-mail cadastrado.
3. O sistema envia um link ao e-mail e exibe sempre a mesma resposta, exista o e-mail ou não.
4. O visitante abre o link, que vale por 1 hora e só pode ser usado uma vez.
5. Informa a nova senha.
6. O sistema confere que a senha é diferente da atual e segue o padrão.
7. O sistema criptografa e salva a nova senha.
8. O sistema confirma a troca e leva o visitante ao login.

**Fluxos alternativos:**

- A1. Link expirado ou já usado: o sistema informa e permite pedir um novo.
- A2. Nova senha igual à anterior: o sistema recusa e pede outra.
- A3. Nova senha fora do padrão: o sistema recusa e pede outra.

#### UC 04 - Validar dados do usuário
**Resumo.** Passo reaproveitado pelos três cadastros: confere se os dados informados seguem as regras antes de salvar.  
**Ator:** Sistema (caso incluído pelo UC02, UC07 e UC27)  
**Pré-condições:** dados preenchidos em um formulário de cadastro.  
**Regras:** RN03–10  
<br><br>

**Fluxo principal:**

1. Confere o CPF ou CNPJ: precisa ser válido e único.
2. Confere se o e-mail é único.
3. Confere os campos obrigatórios do tipo de usuário, com ao menos um telefone e um endereço. Complemento e ponto de referência são opcionais.
4. Confere se a foto está em JPG ou PNG, com até 2 MB.
5. Confere se a senha tem no mínimo 8 caracteres, com letra e número.
6. Se o usuário é uma filial, confere se a Matriz já existe (Esperar resposta do André).
7. Devolve ao caso de uso que chamou: aprovado, ou a lista de erros.

**Fluxos alternativos:**

- A1. Qualquer verificação falha: o sistema devolve a lista de erros, e o cadastro não é salvo.

### Funcionários

#### UC 05 - Visualizar funcionários
**Resumo.** Mostra a lista de funcionários com o perfil de acesso de cada um.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com permissão para ver funcionários.  
**Regras:** RN37  
<br><br>

**Fluxo principal:**

1. O funcionário escolhe a aba de Funcionários.
2. O sistema exibe a lista.

**Fluxos alternativos:**

- A1. Sem permissão: o sistema nega o acesso e informa o usuário.
- A2. Nenhum funcionário cadastrado: o sistema exibe a lista vazia.

#### UC 06 - Filtrar funcionários
**Resumo.** Restringe a lista de funcionários pelos critérios escolhidos.  
**Ator:** Funcionário com permissão.  
**Regras:** RNF 07.  
**Estende:** UC05.  
<br><br>

**Fluxo principal:**

1. O funcionário seleciona os filtros.
2. O sistema atualiza a lista, sem recarregar a página inteira.
3. O funcionário pode limpar o filtro e voltar à lista completa.

**Fluxos alternativos:**

- A1. Nenhum funcionário atende ao filtro: o sistema exibe a lista vazia.

#### UC 07 - Cadastrar funcionários
**Resumo.** O Administrador cadastra um novo funcionário, com dados pessoais, endereço e perfil de acesso.  
**Ator:** Administrador  
**Pré-condições:** autenticado como Administrador.  
**Regras:** RF 01, RN01–10.  
<br><br>

**Fluxo principal:**

1. O Administrador abre a aba de funcionários.
2. O Administrador seleciona a opção "editar".
3. O Administrador seleciona o botão "+".
4. O sistema exibe o formulário: nome, CPF, foto, telefone, e-mail, senha, cargo (perfil) e endereço.
5. O Administrador preenche e confirma.
6. O sistema valida os dados.
7. O sistema criptografa a senha e salva o funcionário.
8. O sistema registra a criação no histórico, sem exibir dados pessoais.
9. O sistema confirma o cadastro.

**Fluxos alternativos:**

- A1. Dados inválidos: o sistema informa o erro e mantém o formulário preenchido.
- A2. O Administrador cancela: nada é salvo.

#### UC 08 - Atribuir perfis
**Resumo.** Um funcionário com permissão troca o perfil de acesso de outro funcionário, concedendo ou retirando acessos.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com a permissão de conceder permissões.  
**Regras:** RN27, RN37, RN40.  
<br><br>

**Fluxo principal:**

1. O Funcionário abre a aba "Funcionários".
2. O Funcionário seleciona a opção "editar".
3. O Funcionário seleciona a opção "lápis".
4. O Funcionário seleciona o Funcionário ao qual quer alterar perfil.
5. O funcionário escolhe o novo perfil e confirma.
6. O sistema salva a troca.
7. O sistema registra a alteração no histórico.

**Fluxos alternativos:**

- A1. Tentativa de conceder acima das próprias permissões ou de mexer nas do Administrador: o sistema recusa.
- A2. Tentativa de Alterar Perfis de cargos "a cima" do próprio: o sistema recusa.
- A2. Sem permissão: o sistema nega o acesso e informa o usuário.
- A3. O funcionário cancela: nada é alterado.

#### UC 09 - Visualizar permissões de um Funcionário
**Resumo.** Mostra as permissões de um funcionário, conforme o perfil dele.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com permissão para consultar funcionários  
**Regras:** RN37, RN40.  
<br><br>

**Fluxo principal:**

1. O Funcionário abre a aba "Funcionários".
2. O Funcionário seleciona a opção "Editar".
3. O Funcionário seleciona o funcionário ao qual quer ver as informações.
4. O sistema exibe o perfil e a lista de permissões que ele concede.

**Fluxos alternativos:**

- A1. Sem permissão: o sistema nega o acesso e informa o usuário.

#### UC 10 - Editar perfil de funcionários
**Resumo.** O Administrador altera dados administrativos de um funcionário já cadastrado. Dados pessoais seguem o sigilo da RN26.  
**Ator:** Administrador.  
**Pré-condições:** autenticado como Administrador e funcionário ativo.  
**Regras:** RF 03, RN26–29  
<br><br>

**Fluxo principal:**

1. O Funcionário abre a aba "Funcionários".
2. O Funcionário seleciona a opção "Editar".
3. O Funcionário seleciona a opção "Lápis".
4. O sistema exibe os campos que podem ser alterados.
5. O Administrador altera os dados e salva.
6. O sistema valida os dados, mantendo o e-mail único.
7. O sistema registra a alteração no histórico, exceto dados pessoais.

**Fluxos alternativos:**

- A1. E-mail já cadastrado ou dado inválido: o sistema informa o erro e não salva.
- A2. Campo bloqueado: o sistema não permite a edição.
- A3. O Administrador cancela: nada é alterado.

#### UC 11 - Inativar funcionário
**Resumo.** O Administrador marca como inativo um funcionário desligado. O registro permanece no banco, para preservar a informação.  
**Ator:** Administrador.  
**Pré-condições:** autenticado como Administrador e funcionário ativo.  
**Regras:** RF 04, RN30–33.  
<br><br>

**Fluxo principal:**

1. O Funcionário abre a aba "Funcionários".
2. O Funcionário seleciona a opção "editar".
3. O Funcionário seleciona a opção "-".
4. O Administrador escolhe o funcionário.
5. Informa o motivo do desligamento.
6. O sistema pede a confirmação.
7. O Administrador confirma.
8. O sistema marca o funcionário como inativo, por exclusão lógica.
9. O sistema registra a ação no histórico (UC38).

**Fluxos alternativos:**

- A1. O Administrador cancela: nada é alterado.

### Perfis e permissões

#### UC 12 - Visualizar perfis de acesso
**Resumo.** Mostra a lista dos perfis de acesso (cargos) existentes no sistema.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com permissão para ver perfis.  
**Regras:** RN37–38  
<br><br>

**Fluxo principal:**

1. O funcionário escolhe a área de Perfis e Permissões.
2. O Funcionário seleciona "Perfis".
3. O sistema exibe a lista, com a descrição de cada perfil, e quantos funcionários cada perfil tem atribuído.

**Fluxos alternativos:**

- A1. Sem permissão: o sistema nega o acesso e informa o usuário.

#### UC 13 - Visualizar todas as permissões
**Resumo.** Mostra a lista geral de todas as permissões do sistema, usada para montar ou conferir os perfis.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com permissão para ver perfis.  
**Regras:** RN37–38.  
<br><br>

**Fluxo principal:**

1. O funcionário escolhe a aba de Perfis e Permissões.
2. O Funcionário seleciona "Permissões".
3. O Sistema exibe todas as permissões, com o nome e a descrição de cada uma.

**Fluxos alternativos:**

- A1. Sem permissão: o sistema nega o acesso e informa o usuário.

#### UC 14 - Cadastrar perfil de acesso
**Resumo.** O Administrador cria um novo perfil e escolhe quais permissões ele terá.  
**Ator:** Administrador.  
**Pré-condições:** autenticado como Administrador.  
**Regras:** RN37–38, RN43.  
<br><br>

**Fluxo principal:**

1. O Administrador escolhe a área de Perfis e Permissões.
2. O Administrador seleciona "Perfis".
3. O Administrador seleciona "Editar".
4. O Administrador seleciona "+".
5. O Administrador informa o Nome do Perfil.
6. O Administrador Informa a descrição do perfil.
7. Marca as permissões que o perfil terá.
8. Confirma, e o sistema salva o perfil.
9. O sistema registra a criação no histórico.

**Fluxos alternativos:**

- A1. Dados obrigatórios faltando: o sistema informa o erro e mantém o formulário.
- A2. O Administrador cancela: nada é salvo.

#### UC 15 - Editar perfil de acesso
**Resumo.** O Administrador altera a descrição de um perfil e marca ou desmarca as suas permissões, concedendo e revogando acessos.  
**Ator:** Administrador.  
**Pré-condições:** autenticado como Administrador e perfil existente.  
**Regras:** RN38, RN40, RN43.  
<br><br>

**Fluxo principal:**

1. O Administrador escolhe a área de Perfis e Permissões.
2. O Administrador seleciona "Perfis".
3. O Administrador seleciona "Editar".
4. O Administrador seleciona "Lápis".
5. Altera o nome, a descrição e marca ou desmarca permissões.
6. Salva, e o sistema atualiza o perfil.
7. O sistema registra a alteração no histórico, com o valor antigo e o novo.

**Fluxos alternativos:**

- A1. Perfil do Root: o sistema não o edita, e qualquer mudança é feita pela equipe de desenvolvimento.
- A2. O Administrador cancela: nada é alterado.

#### UC 16 - Desativar perfil de acesso
**Resumo.** O Administrador desativa um perfil que não é mais usado.  
**Ator:** Administrador.  
**Pré-condições:** autenticado como Administrador e perfil sem funcionários vinculados.  
**Regras:** RN38, RN42, RN43.  
<br><br>

**Fluxo principal:**

1. O Administrador escolhe a área de Perfis e Permissões.
2. O Administrador seleciona "Perfis".
3. O Administrador seleciona "Editar".
4. O Administrador seleciona "-".
5. O sistema confere se nenhum funcionário usa o perfil.
6. O sistema pede a confirmação, e o Administrador confirma.
7. O sistema desativa o perfil.
8. O sistema registra a ação no histórico.

**Fluxos alternativos:**

- A1. Perfil em uso: o sistema recusa e pede que os funcionários sejam reatribuídos antes.
- A2. Perfil do Root: o sistema não permite.
- A3. O Administrador cancela: nada é alterado.

### Planos

#### UC 17 - Visualizar planos
**Resumo.** Mostra os planos oferecidos pela empresa e os seus preços.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com permissão para ver planos.  
**Regras:** RF 06, RN44  
<br><br>

**Fluxo principal:**

1. O funcionário escolhe a aba de Planos.
2. O sistema exibe a lista de planos, com a descrição e o preço de cada um.

**Fluxos alternativos:**

- A1. Sem permissão: o sistema nega o acesso e informa o usuário.
- A2. Nenhum plano cadastrado: o sistema exibe a lista vazia com um aviso.

#### UC 18 - Filtrar planos
**Resumo.** Restringe a lista de planos pelos critérios escolhidos. É opcional na consulta.  
**Ator:** Funcionário com permissão.  
**Pré-condições: Funcionário autenticado com permissão.**  
**Regras:** RNF 07.  
**Estende:** UC17.  
<br><br>

**Fluxo principal:**

1. O funcionário informa os critérios do filtro.
2. O sistema atualiza a lista, sem recarregar a página inteira.
3. O funcionário pode limpar o filtro e voltar à lista completa.

**Fluxos alternativos:**

- A1. Nenhum plano atende ao filtro: o sistema exibe um aviso de lista vazia.

#### UC 19 - Editar dados do plano
**Resumo.** O funcionário com permissão altera o nome, a descrição e o preço de um plano. A mudança de preço segue as regras de desconto do plano anual e de vigência.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado, com permissão para alterar planos, e plano ativo.  
**Regras:** RF 06, RN19, RN44–48, RN52.  
<br><br>

**Fluxo principal:**

1. O Funcionário escolhe a aba Planos.
2. O Funcionário seleciona "Editar".
3. O Funcionário seleciona "Lápis".
4. O Funcionário seleciona o plano a qual quer editar.
5. Altera os dados e, se for o caso, o preço.
6. Salva as alterações.
7. O sistema valida o preço: maior que zero e, no plano anual, menor que 12 vezes o preço do mensal de mesma frequência.
8. O sistema atualiza o plano.
9. O sistema registra a alteração no histórico, com o valor antigo e o novo.

**Fluxos alternativos:**

- A1. Preço inválido: o sistema recusa e informa a regra que não foi cumprida.
- A2. Sem permissão: o sistema nega o acesso e informa o usuário.
- A3. Plano de cliente PJ: a alteração do valor depende da aprovação da empresa contratante, e sem aprovação vale o preço anterior.
- A4. O funcionário cancela: nada é alterado.

#### UC 20 - Cadastrar plano
**Resumo.** O Administrador cria um novo plano.  
**Ator:** Administrador.  
**Pré-condições:** Autenticado como Administrador.  
**Regras:** RN44–46, RN52  
<br><br>

**Fluxo principal:**

1. O Administrador escolhe a aba de Planos.
2. O Administrador seleciona "Editar".
3. O Administrador seleciona "+".
4. O Administrador Informa nome, descrição e preço.
5. O sistema valida o preço.
6. O sistema salva o plano.
7. O sistema registra a criação no histórico.

**Fluxos alternativos:**

- A1. Preço inválido: o sistema recusa e informa a regra que não foi cumprida.
- A2. O Administrador cancela: nada é salvo.

#### UC 21 - Desativar plano
**Resumo.** O Administrador desativa um plano que não será mais oferecido. O registro permanece no banco, porque planos vinculados a clientes nunca são apagados.  
**Ator:** Administrador.  
**Pré-condições:** autenticado como Administrador e plano ativo.  
**Regras:** RN50, RN31.  
<br><br>

**Fluxo principal:**

1. O Administrador escolhe a aba de Planos.
2. O Administrador seleciona "Editar".
3. O Administrador seleciona "-".
4. O sistema pede a confirmação, e o Administrador confirma.
5. O sistema marca o plano como inativo, por exclusão lógica.
6. O sistema registra a ação no histórico.

**Fluxos alternativos:**

- A1. O Administrador cancela: nada é alterado.

### Produtos

#### UC 22 - Visualizar produtos
**Resumo.** Mostra os produtos oferecidos e os seus preços.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com permissão para ver produtos.  
**Regras:** RF 07, RN49  
<br><br>

**Fluxo principal:**

1. O funcionário escolhe a aba Produtos.
2. O sistema exibe a lista de produtos, com a descrição e o preço de cada um.

**Fluxos alternativos:**

- A1. Sem permissão: o sistema nega o acesso e informa o usuário.
- A2. Nenhum produto cadastrado: o sistema exibe a lista vazia.

#### UC 23 - Filtrar produtos
**Resumo.** Restringe a lista de produtos pelos critérios escolhidos. É opcional na consulta.  
**Ator:** Funcionário com permissão.  
**Regras:** RNF 07  
**Estende:** UC22.  
<br><br>

**Fluxo principal:**

1. O funcionário seleciona os critérios do filtro.
2. O sistema atualiza a lista, sem recarregar a página inteira.
3. O funcionário pode limpar o filtro e voltar à lista completa.

**Fluxos alternativos:**

- A1. Nenhum produto atende ao filtro: o sistema exibe um aviso de lista vazia.

#### UC 24 - Editar dados do produto
**Resumo.** O funcionário com permissão altera o nome, a descrição e o preço de um produto.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado, com permissão para alterar produtos, e produto ativo.  
**Regras:** RF 07, RN49, RN52.  
<br><br>

**Fluxo principal:**

1. O Funcionário escolhe a aba de Produtos.
2. O Funcionário seleciona "Editar".
3. O Funcionário seleciona "Lápis".
4. Altera os dados.
5. Salva as alterações.
6. O sistema atualiza o produto.
7. O sistema registra a alteração no histórico, com o valor antigo e o novo.

**Fluxos alternativos:**

- A1. Preço inválido: o sistema recusa e informa o erro.
- A2. Sem permissão: o sistema nega o acesso e informa o usuário.
- A3. O funcionário cancela: nada é alterado.

#### UC 25 - Cadastrar produto
**Resumo.** O Administrador cadastra um novo produto oferecido pela empresa.  
**Ator:** Administrador  
**Pré-condições:** autenticado como Administrador.  
**Regras:** RN49.  
<br><br>

**Fluxo principal:**

1. O Administrador escolhe a aba de Produtos.
2. O Administrador seleciona "Editar".
3. O Administrador seleciona "+".
4. Informa nome, descrição e preço.
5. Confirma.
6. O sistema confere se o preço é maior que zero.
7. O sistema salva o produto.
8. O sistema registra a criação no histórico.

**Fluxos alternativos:**

- A1. Preço inválido: o sistema recusa e informa o erro.
- A2. O Administrador cancela: nada é salvo.

#### UC 26 - Inativar produto
**Resumo.** O Administrador inativa um produto que não será mais oferecido. O registro permanece no banco.  
**Ator:** Administrador.  
**Pré-condições:** autenticado como Administrador e produto ativo.  
**Regras:** RN50, RN31.  
<br><br>

**Fluxo principal:**

1. O Administrador escolhe a aba de Produtos.
2. O Administrador seleciona "Editar".
3. O Administrador seleciona "-".
4. O sistema pede a confirmação, e o Administrador confirma.
5. O sistema marca o produto como inativo, por exclusão lógica.
6. O sistema registra a ação no histórico.

**Fluxos alternativos:**

- A1. O Administrador cancela: nada é alterado.

### Clientes

#### UC 27 - Cadastrar cliente pelo sistema
**Resumo.** O funcionário com permissão cadastra o cliente diretamente no sistema, para quem prefere falar com uma pessoa em vez de usar o site.  
**Ator:** Funcionário com permissão:  
**Pré-condições:** autenticado e com permissão para cadastrar clientes:  
**Regras:** RF 01, RN01–10  
**Inclui:** UC04  
<br><br>

**Fluxo principal:**

1. O Funcionário escolhe a aba de Clientes.
2. O Funcionário seleciona "Editar".
3. O Funcionário seleciona "+".
4. O Funcionário escolhe se é pessoa física ou jurídica.
5. O sistema exibe o formulário correspondente.
6. O funcionário preenche os dados junto com o cliente (pessoalmente ou por telefone), e escolhe o plano e o dia de coleta.
7. O sistema valida os dados.
8. Um link é enviado para o Email informado.
9. A senha de acesso é definida e criptografada.
10. O método de pagamento é informado e "cadastrado".
11. O sistema salva o cliente.
12. O sistema confirma o cadastro.

**Fluxos alternativos:**

- A1. Dados inválidos: o sistema informa o erro e mantém o formulário preenchido.
- A2. Sem permissão: o sistema nega o acesso e informa o usuário.
- A3. O funcionário cancela: nada é salvo.

#### UC 28 - Visualizar clientes e seus planos
**Resumo.** Mostra a lista de clientes e seus planos/informações pertinentes.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com permissão para ver clientes.  
**Regras:** RN26.  
<br><br>

**Fluxo principal:**

1. O Funcionário escolhe a aba de Clientes.
2. O sistema exibe a lista, com o plano contratado, data de cadastro, data de renovação do plano.

**Fluxos alternativos:**

- A1. Sem permissão: o sistema nega o acesso e informa o usuário.
- A2. Nenhum cliente cadastrado: o sistema exibe a lista vazia com um aviso.

#### UC 29 - Filtrar clientes
**Resumo.** Restringe a lista de clientes pelos critérios escolhidos. É opcional na consulta.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** lista de clientes aberta.  
**Regras:** RNF 07  
**Estende:** UC28.  
<br><br>

**Fluxo principal:**

1. O funcionário informa os critérios do filtro.
2. O sistema atualiza a lista, sem recarregar a página inteira.
3. O funcionário pode limpar o filtro e voltar à lista completa.

**Fluxos alternativos:**

- A1. Nenhum cliente atende ao filtro: o sistema exibe a lista vazia.

#### UC 30 - Inativar clientes
**Resumo.** O Administrador marca como inativo um cliente que cancelou o contrato. O registro permanece no banco, para preservar a informação.  
**Ator:** Administrador.  
**Pré-condições:** autenticado como Administrador e cliente ativo.  
**Regras:** RF 04, RN30–36.  
<br><br>

**Fluxo principal:**

1. O Administrador escolhe a aba de Clientes.
2. O Administrador seleciona "Editar".
3. O Administrador seleciona "-".
4. Informa o motivo, que é o cancelamento do contrato.
5. O sistema pede a confirmação, e o Administrador confirma.
6. O sistema marca o cliente como inativo, por exclusão lógica.
7. Se o cliente é uma Matriz, o sistema inativa também todas as suas filiais.
8. O sistema cancela as coletas futuras .
9. O sistema registra a ação no histórico.

**Fluxos alternativos:**

- A1. O Administrador cancela: nada é alterado.

### Perfil do usuário

#### UC 31 - Visualizar perfil
**Resumo.** O usuário vê os seus próprios dados cadastrais. Os campos bloqueados aparecem somente para leitura.  
**Ator:** Usuário.  
**Pré-condições:** autenticado.  
**Regras:** RF 03, RN26.  
<br><br>

**Fluxo principal:**

1. O usuário escolhe Meu perfil.
2. O sistema exibe os dados do usuário.

**Fluxos alternativos:**

- Não tem.

#### UC 32 - Alterar dados cadastrais
**Resumo.** O usuário altera os dados do próprio perfil que o sistema libera para o seu tipo.  
**Ator:** Usuário.  
**Pré-condições:** autenticado.  
**Regras:** RF 03, RN25–29.  
<br><br>

**Fluxo principal:**

1. O usuário abre o perfil e escolhe Editar.
2. O sistema libera os campos do seu tipo: nome, foto, telefone, endereço e e-mail para pessoas, e nome fantasia, foto ou logo, telefone, endereço e e-mail para empresas.
3. O usuário altera os dados e salva.
4. O sistema valida os dados, mantendo o e-mail únco e a foto em JPG ou PNG com até 2 MB.
5. O sistema atualiza o perfil, sem exibir a alteração no histórico.

**Fluxos alternativos:**

- A1. E-mail já cadastrado ou dado inválido: o sistema informa o erro e não salva.
- A2. Campo bloqueado: o sistema não permite a edição.
- A3. O usuário cancela: nada é alterado.

#### UC 33 - Alterar senha
**Resumo.** O usuário troca a própria senha.  
**Ator:** Usuário.  
**Pré-condições:** autenticado.  
**Regras:** RF 03, RN10.  
<br><br>

**Fluxo principal:**

1. O usuário escolhe Alterar senha.
2. Informa a senha atual e a nova senha.
3. O sistema confere a senha atual e se a nova segue o padrão.
4. O sistema criptografa e salva a nova senha.
5. O sistema confirma a troca.

**Fluxos alternativos:**

- A1. Senha atual incorreta: o sistema recusa a troca.
- A2. Nova senha fora do padrão: o sistema recusa e pede outra.
- A3. O usuário cancela: nada é alterado.

#### UC 34 - Alterar preferências
**Resumo.** O usuário escolhe suas preferências e o sistema guarda a escolha no perfil.  
**Ator:** Usuário.  
**Pré-condições:** autenticado.  
**Regras:** RNF 04, RNF 08.  
<br><br>

**Fluxo principal:**

1. O usuário abre as configurações.
2. O Usuário altera duas preferências sobre o sistema.
3. O sistema aplica a escolha na hora.
4. O sistema salva as preferências no perfil do usuário.

**Fluxos alternativos:**

- A1. O usuário desfaz a escolha: o sistema volta à preferência anterior.

### Notificações

#### UC 35 - Gerar notificações
**Resumo.** O sistema cria avisos para um ou vários usuários quando acontece algo relevante.  
**Ator:** Sistema.  
**Pré-condições:** ocorrência de um evento que gera aviso.  
**Regras:** RF 13, RN74, RN76.  
<br><br>

**Fluxo principal:**

1. Um evento no sistema dispara a geração da notificação.
2. O sistema monta a notificação: nome, data de criação, origem (sistema financeiro ou logístico) e conteúdo.
3. O sistema define o destinatário, que pode ser um ou vários usuários.
4. O sistema salva a notificação como não lida.

**Fluxos alternativos:**

- A1. Destinatário inativo: o sistema não entrega a notificação.

#### UC 36 - Visualizar notificações
**Resumo.** O usuário vê as suas notificações, com as não lidas em destaque.  
**Ator:** Usuário.  
**Pré-condições:** autenticado.  
**Regras:** RF 13, RN74.  
<br><br>

**Fluxo principal:**

1. O usuário clica nas Notificações.
2. O sistema exibe a lista, com nome, data e origem, e destaca as não lidas.
3. O usuário pode abrir uma notificação para ver o conteúdo.

**Fluxos alternativos:**

- A1. Nenhuma notificação: o sistema exibe um aviso de lista vazia e o ícone fica vazio.

#### UC 37 - Marcar notificação como lida
**Resumo.** O usuário visualiza uma notificação e ela é marcada como lida.  
**Ator:** Usuário.  
**Pré-condições:** autenticado e com uma notificação não lida.  
**Regras:** RN75.  
<br><br>

**Fluxo principal:**

1. O usuário abre a notificação.
2. O sistema registra a data de leitura.
3. O sistema passa a exibir a notificação como lida, sem apagá-la.

**Fluxos alternativos:**

- A1. Notificação já lida: não acontece nada.

### Histórico

#### UC 38 - Registrar ação no histórico
**Resumo.** Sempre que dados são criados, alterados ou inativados, o sistema grava um registro no histórico que ninguém consegue editar ou apagar.  
**Ator:** Sistema, acionado por outros casos de uso.  
**Pré-condições:** ação concluída em outro caso de uso.  
**Regras:** RF 09, RN29, RN64–68.  
<br><br>

**Fluxo principal:**

1. Outro caso de uso conclui uma criação, alteração, inativação ou mudança de status.
2. O sistema monta o registro: data e hora, descrição, o que foi alterado, valor antigo e valor novo.
3. O sistema identifica o autor: nome e cargo do funcionário, guardados como texto no momento da ação. Para um cliente, o nome e o tipo Cliente. Para ações automáticas, Sistema.
4. O sistema grava o registro.

**Fluxos alternativos:**

- A1. Alteração de dado pessoal: o dado não é exibido no histórico.
- A2. Falha ao gravar o registro: o sistema desfaz a ação original.

#### UC 39 - Visualizar histórico
**Resumo.** O funcionário com permissão consulta os registros do histórico, sem poder alterá-los.  
**Ator:** Funcionário com permissão.  
**Pré-condições:** autenticado e com permissão para consultar o histórico.  
**Regras:** RF 09, RN64–70.  
<br><br>

**Fluxo principal:**

1. O funcionário escolhe a aba Histórico.
2. O sistema exibe os registros, dos mais recentes aos mais antigos, com todos os campos.
3. O funcionário pode filtrar por período ou exportar.

**Fluxos alternativos:**

- A1. Sem permissão: o sistema nega o acesso e informa o usuário.
- A2. Nenhum registro: o sistema exibe um aviso de lista vazia.

#### UC 40 - Filtrar dados do histórico
**Resumo.** Restringe a lista do histórico a um período. O filtro só muda a visualização.  
**Ator:** Funcionário com permissão.  
**Regras:** RN69, RNF 07  
**Estende:** UC39.  
<br><br>

**Fluxo principal:**

1. O funcionário escolhe o período no filtro.
2. O sistema atualiza a lista, sem recarregar a página inteira.
3. Os registros em si não são alterados.

**Fluxos alternativos:**

- A1. Nenhum registro no período: o sistema exibe um aviso de lista vazia.

#### UC 41 - Exportar histórico
**Resumo.** O funcionário com permissão gera um arquivo com os registros do histórico.  
**Ator:** Funcionário com permissão  
**Pré-condições:** permissão para acessar o histórico.  
**Regras:** RN64.  
<br><br>

**Fluxo principal:**

1. O Funcionário escolhe a aba do Histórico.
2. O Funcionário seleciona "Exportar".
3. Escolhe o formato do arquivo.
4. O sistema gera o arquivo com os registros exibidos, respeitando o filtro atual.
5. O funcionário baixa o arquivo.

**Fluxos alternativos:**

- A1. Nenhum registro para exportar: o sistema informa e não gera o arquivo.

## 2.5-Imagem dos Diagramas de Casos de Uso

Imagem 01 - Diagrama "Visão Geral"

<img width="1592" height="889" alt="Visão Geral" src="https://github.com/user-attachments/assets/38670118-65fa-4a92-8dfd-d923e871b890" />

Fonte: Autores.
<br><br><br>

Imagem 02 - Diagrama "Acesso ao Sistema"

<img width="1108" height="793" alt="Acesso ao Sistema" src="https://github.com/user-attachments/assets/843d9eef-b07f-43aa-897f-7b0edebce3a9" />

Fonte: Autores.
<br><br><br>

Imagem 03 - Diagrama "Funcionários"

<img width="1168" height="716" alt="Funcionarios" src="https://github.com/user-attachments/assets/b6e1c4e2-d35e-4581-9a42-2c83c35b9c6f" />

Fonte: Autores.
<br><br><br>

Imagem 04 - Diagrama "Perfil e Permissões"

<img width="1430" height="709" alt="Perfis e Permissoes" src="https://github.com/user-attachments/assets/d1857070-5ea7-439a-b873-f98595187f6f" />

Fonte: Autores.
<br><br><br>

Imagem 05 - Diagrama "Planos"

<img width="1152" height="668" alt="Planos" src="https://github.com/user-attachments/assets/57fb8530-c86b-4aff-afc1-96f3e07cc39b" />

Fonte: Autores.
<br><br><br>

Imagem 06 - Diagrama "Produtos"

<img width="1110" height="674" alt="Produtos" src="https://github.com/user-attachments/assets/acf41d66-b8cc-45fc-9eb3-2e863a9cda67" />

Fonte: Autores.
<br><br><br>

Imagem 07 - Diagrama "Clientes"

<img width="1289" height="666" alt="Clientes" src="https://github.com/user-attachments/assets/873cd7ae-431c-4e69-a9b7-3ec72e4ac11e" />

Fonte: Autores.
<br><br><br>

Imagem 08 - Diagrama "Perfil do Usuário"

<img width="801" height="596" alt="Perfil do Usuário" src="https://github.com/user-attachments/assets/998ff465-01c5-4c2a-a93c-3f0c46497bbd" />

Fonte: Autores.
<br><br><br>

Imagem 09 - Diagrama "Histórico"

<img width="921" height="666" alt="Historico" src="https://github.com/user-attachments/assets/e8a8c4fa-d37d-4320-8d56-27a5b671a4fb" />

Fonte: Autores.
<br><br><br>

## 2.6-Diagrama de Classes

Imagem 10 - Diagrama de Classes

<img width="1885" height="1410" alt="Class Diagram0" src="https://github.com/user-attachments/assets/6087f543-0c1f-4d58-afda-cac645951509" />

Fonte: Autores.


# 3-Regras-de-Negocios

## 3.1-Regras de Negócios

### 3.1.1-Tipos de usuário e cadastro (RF 01)

- **RN 01** Existem quatro tipos de usuário: Funcionário, Cliente Pessoa Física, Cliente Pessoa Jurídica e Administrador Root.
- **RN 02** O Administrador Root é criado somente direto no banco de dados. Nenhuma tela o edita ou inativa.
- **RN 03** CPF e CNPJ devem ser válidos (dígitos verificadores) e únicos no sistema.
- **RN 04** O e-mail é único entre todos os usuários, pois também serve de login.
- **RN 05** Os dados listados como necessários no RF 01 são obrigatórios para cada tipo de usuário. Complemento e ponto de referência são opcionais.
- **RN 06** A foto (ou logo) é em formatos PNG ou JPG de até 2MB. Caso não inserida, será colocado a imagem de um usuário padrão.
- **RN 07** Um usuário pode ter mais de um telefone e mais de um endereço, mas o cadastro exige ao menos um de cada.
- **RN 08** Cliente PJ do tipo Filial só é cadastrado vinculado a uma Matriz já existente. Matriz não informa matriz, e uma filial não pode ser matriz de outra.
- **RN 09** Somente o Administrador cadastra funcionários.
- **RN 10** A senha segue requisitos mínimos (8 caracteres, com letra e número) e é sempre armazenada criptografada, nunca em texto puro (RNF 06).

### 3.1.2-Assinatura, titular e membros

- **RN 11** Todo cliente, pessoa física ou empresa, possui uma assinatura de um plano.
- **RN 12** Cada assinatura tem exatamente um titular, que é o administrador da conta.
- **RN 13** Outras pessoas da mesma casa ou empresa entram como membros: têm acesso próprio, sem pagar um plano novo. Uma casa ou empresa paga uma assinatura só.
- **RN 14** Cada usuário pertence a uma única assinatura.
- **RN 15** Só o titular altera o plano, o endereço de coleta e cancela a assinatura. Os membros consultam a agenda, confirmam coletas e recebem notificações.
- **RN 16** O titular adiciona e remove membros. (Pensar Melhor)
- **RN 17** O titular só pode ser inativado ou substituído depois de transferir a titularidade a um membro (pelo próprio titular ou pelo Administrador).
- **RN 18** Cancelar o contrato inativa a assinatura e o acesso de todos os membros.
- **RN 19** A assinatura registra a data de início e o preço contratado no momento. Se o preço for alterado, o novo preço só será aplicado na renovação (mensal ou anual).
- **RN 20** O plano mensal dura 1 mês e o anual dura 12 meses, contados da data de início.

### 3.1.3-Login (RF 02)

- **RN 21** O login usa CPF/CNPJ ou e-mail, mais a senha.
- **RN 22** Usuário não cadastrado ou inativo não acessa o sistema.
- **RN 23** A mensagem de erro é genérica, sem revelar se o usuário ou a senha estava errado.

### 3.1.4-Perfil (RF 03)

- **RN 24** O usuário edita apenas os campos liberados para o seu tipo: Pessoas (nome, foto, telefone, endereço, e-mail, senha) e Empresas (nome fantasia, foto/logo, telefone, endereço, e-mail, senha).
- **RN 25** CPF/CNPJ, Inscrição Estadual, Plano Contratado e Razão Social são somente leitura. Alteração à pensar.
- **RN 26** O cargo do funcionário só é alterado por quem tem permissão para isso.
- **RN 27** E-mail alterado continua obedecendo à unicidade da RN04.
- **RN 28** Toda alteração de perfil gera registro no histórico, sem mostrar dados sensíveis (Número do Cpf, Senha, Telefone).

### 3.1.5-Inativação de usuários (RF 04)

- **RN 29** Somente o Administrador (ou perfil com permissão) inativa usuários.
- **RN 30** Inativar é exclusão lógica: o registro permanece no banco, marcado como inativo, para preservar a informação.
- **RN 31** Funcionário é inativado por desligamento, e cliente por cancelamento de contrato. O motivo é registrado.
- **RN 32** Usuário inativo não acessa o sistema e não aparece nas listas de trabalho, mas continua aparecendo nas consultas ao histórico.
- **RN 33** CPF/CNPJ e e-mail de inativos continuam reservados para possível recadastro do mesmo cliente.
- **RN 34** Caso uma Empresa Matriz seja inativada, todas as Filiais a seguem.
- **RN 35** Coletas futuras de uma assinatura inativada são canceladas.

### 3.1.6-Perfis e permissões

- **RN 35** Cada funcionário tem um perfil (cargo), e cada perfil tem um conjunto de permissões. O funcionário só executa o que o seu perfil permite.
- **RN 36** O Administrador cria, edita e desativa perfis e escolhe as permissões de cada um.
- **RN 37** Permissões são distribuídas por quem possui a permissão de "distribuir permissões". E nenhuma permissão distribuída pode ser "maior" que as pertencentes ao funcionário.
- **RN 38** O perfil do Root não pode ser editado nem removido por ele. Tendo que ser alterado diretamente no banco de dados pelos devs.
- **RN 39** Perfil em uso por algum funcionário não pode ser removido antes de reatribuir essas pessoas.
- **RN 40** Alterar um perfil ou suas permissões gera registro no histórico.

### 3.1.7-Planos e produtos (RF 06 e RF 07)

- **RN 41** Existem quatro planos: Anual Semanal, Anual Quinzenal, Mensal Semanal e Mensal Quinzenal.
- **RN 42** Só quem tem permissão altera preços, e o preço deve ser maior que zero.
- **RN 43** O preço do plano anual deve ser menor que 12 vezes o preço do mensal de mesma frequência. É o desconto do plano anual.
- **RN 44** O novo preço vale para novas contratações e renovações, sem alterar contratos em andamento *(sugestão)*.
- **RN 45** Para cliente PJ, a alteração do valor do plano depende da aprovação da empresa contratante. Sem aprovação, vale o preço anterior. Prazo e forma da aprovação na Parte C.
- **RN 46** Os produtos oferecidos são Adubo Orgânico e Fertilizante. O preço deve ser maior que zero, e só quem tem permissão o altera.
- **RN 47** Planos e produtos com assinaturas ou vendas associadas nunca são apagados, apenas inativados.
- **RN 48** Cada item de venda guarda o valor do produto no momento da venda, e o valor total é a soma de quantidade × valor dos itens.
- **RN 49** Toda alteração de preço gera registro no histórico.

### 3.1.8-Agenda e coletas (RF 05)

- **RN 50** Toda coleta pertence a uma assinatura, e não a um usuário individual, para que uma casa ou empresa não tenha coletas duplicadas.
- **RN 51** Cada coleta tem um status: Agendada, Coletada, Cancelada (o cliente cancelou), Faltada (o cliente não compareceu) ou Não realizada (a empresa não coletou).
- **RN 52** A frequência segue o plano: semanal a cada 7 dias e quinzenal a cada 14.
- **RN 53** O dia da coleta é escolhido pelo cliente ao se cadastrar.
- **RN 54** A agenda exibe calendário, dia atual, dias coletados, cancelados e faltados, e os clientes agendados para cada dia.
- **RN 55** Só quem tem permissão altera o status de uma coleta (coletador). Cancelamentos são feitos automaticamente pelo sistema.
- **RN 56** Toda mudança de status gera registro no histórico. (à pensar).

### 3.1.9-Esqueceu a senha (RF 08)

- **RN 57** A troca de senha exige confirmação por link enviado ao e-mail cadastrado.
- **RN 58** O link vale por tempo limitado e só pode ser usado uma vez (Tempo de Uma Hora).
- **RN 59** A nova senha não pode ser igual à anterior. A checagem compara a senha nova com o hash atual, e não dois hashes entre si.
- **RN 60** A resposta é a mesma exista o e-mail ou não, para não revelar quem é cadastrado.

### 3.1.10-Histórico imutável (RF 09)

- **RN 61** O histórico só recebe inserções. Ninguém edita ou exclui um registro, nem o Root, e o banco reforça isso com permissões de apenas inserir e consultar.
- **RN 62** Cada registro guarda data e hora, descrição, o que foi alterado, valor antigo, valor novo e o autor com nome e cargo.
- **RN 63** O nome e o cargo do autor são guardados como texto no momento da ação, para não mudarem se o cargo for renomeado depois. Quando o autor é um cliente, registra-se o nome dele e o tipo Cliente.
- **RN 64** Ações automáticas do sistema aparecem com o autor "Sistema".
- **RN 65** Criação, alteração, inativação e mudança de status geram registro.
- **RN 66** O filtro por período (Hoje, Esta Semana, Este Mês, Este Ano, 5 Anos, Total) só muda a visualização.
- **RN 67** O histórico é compartilhado com a parte de Logística, e campos adicionais serão definidos depois.

### 3.1.11-Pesquisa, edição de tabelas e notificações (RF 11, 12 e 13)

- **RN 68** A pesquisa respeita as permissões: cada usuário só encontra o que tem direito de ver, e o cliente só vê dados da própria assinatura.
- **RN 69** O botão de edição aparece só em tabelas editáveis e só para quem tem permissão. Remover um registro significa inativá-lo.
- **RN 70** Toda edição salva gera registro no histórico.
- **RN 71** A notificação tem nome, data de criação, origem (sistema financeiro ou logístico), conteúdo e marca de lida ou não lida.
- **RN 72** Sem data de leitura, a notificação está não lida. Marcá-la como lida não a apaga.
- **RN 73** Notificações são geradas pelo sistema para os usuários. Mudança de preço para clientes PJ são discutidas por fora.

## 3.2-Modelo de Negócios Canvas

### 3.2.1-Parcerias Chave
Segmento destinado a definir quais serão os parceiros comerciais que irão apoiar as operações, como fornecedores ou alianças estratégicas.

- Fatec – Jahu
- Húmus – Compostagem

### 3.2.2-Atividades Chave
Segmento destinado a definir quais serão as atividades essenciais e indispensável para criar, entregar e operar sua proposta de valor corretamente.

- Desenvolvimento do Frontend da aplicação.
- Desenvolvimento do Backend da aplicação.
- Modelagem do Banco de Dados da Aplicação.
- Criação da Landpage do site.

### 3.2.3-Recursos Chave
Segmento destinado a definir quais serão os ativos/ferramentas essenciais e indispensável para criar, entregar e operar sua proposta de valor corretamente.

- Máquinas para desenvolvimento e testes.
- Sistema de Gerenciamento de Tarefas.

### 3.2.4-Proposta de Valor
Segmento destinado a definir quais serão os benefícios exclusivos e o valor que sua empresa oferece aos clientes e beneficiários.

- Criar um sistema que ajude a empresa Húmus-Compostagem a realizar seu trabalho com mais eficiência.
- Desenvolver uma interface de cadastro/visualização de Clientes e Funcionários para o controle de pessoas atreladas a empresa.
- Desenvolver um sistema de Agenda para mostrar ao usuário datas importantes para o serviço.
- Desenvolver um sistema totalmente personalidade para a Húmus-Compostagem.

### 3.2.5-Relacionamento
Segmento destinado a definir como irá funcionar a interação e o desenvolvimento da comunicação com o cliente.

- CRM (Customer Relationship Management)
- Suporte Técnico
- Manutenção

### 3.2.6-Canais
Segmento destinado a definir como irá alcançar e entregar sua proposta de valor aos segmentos do público-alvo.

- Instagram da Empresa.
- Site da Húmus-Compostagem.
- Clientes da Empresa.
- Funcionários da Empresa.

### 3.2.7-Segmento de Mercado
Segmento destinado a definir quais serão os grupos ou comunidades que irão se beneficiar com o produto e serviços desenvolvido.

- Empresa de Compostos de Resíduos Orgânicos.

### 3.2.8-Estrutura de Custo
Segmento destinado a definir a composição de todas as despesas que uma empresa passa para operar, produzir e entregar seus produtos ou serviços.

- Hospedagem em Nuvem.
- Compra de Domínio Web.
- Certificação de Proteção Web.

### 3.2.9-Fonte de Receita
Segmento destinado a definir quais serão os diferentes meios que a empresa irá gerar dinheiro a partir dos seus produtos e serviços, ou seja, como ela captura valor.

- Planos e produtos vendidos pela empresa parceira.

## 3.3-Imagem do Modelo Canvas

Imagem 11 - Modelo Canvas

<img width="1920" height="1080" alt="Navy Blue and White Friendly Rounded Business Model Canvas Brainstorm (1)" src="https://github.com/user-attachments/assets/f789a9f7-1d71-48c6-9b8b-62af38691d8d" />

Fonte: Autores.

# 4-Estudo-de-Viabilidade

## 4.1-Viabilidade de Mercado
Sistema simples e que proporciona melhora visualização e administração dos dados por baixo custo. Adaptado para atender melhor as necessidades do cliente que sistemas comuns de gerenciamento.

## 4.2-Viabilidade Técnica
Acesso a computadores da faculdade, notebooks pessoais e assistência dos professores.

## 4.3-Viabilidade Financeira
Foram utilizadas tecnologias gratuitas para desenvolver o projeto (hospedagens locais e banco de dados open-source).

Na aplicação do projeto terá o custo recorrente de hospedar o site e de Domínio, que são custos baixos e viáveis.

## 4.4-Viabilidade Operacional
Muito viável, o desenvolvimento do projeto proporcionará melhorias realistas ao longo do tempo, sem custos relevantes para ser elaborado.

## 4.5-Conclusão
Devido a reais possibilidades de crescimento da empresa, pelo desenvolvimento técnico que será adquirido ao decorrer do projeto, pela disponibilidade de máquinas para trabalhar e por bom planejamento, ideias para implementar no site e resolver dificuldades no negócio da Húmus-Compostagem avaliamos que esse projeto é viável para desenvolvimento.

# 5-Design

## 5.1-Paletas de Cores

Imagem 12 - Paleta de Cores Brand

<img width="900" alt="Paleta de Cores Brand" src="https://github.com/user-attachments/assets/3d603838-bfea-41af-bf14-84f8fcf5e936" />

Fonte: Autores.

Imagem 13 - Paleta de Cores Sistema Administrativo

<img width="900" alt="Paleta de Cores Sistema Administrativo" src="https://github.com/user-attachments/assets/bd6ef762-11ba-4b1a-9280-aa5f89affedd" />

Fonte: Autores.

## 5.2-Tipografia
- Freestyle Script
- Science Gothic
- Gilroy
- AnonymousPro

## 5.3-Logo

Imagem 14 - Logo

<img width="837" alt="Logo" src="https://github.com/user-attachments/assets/fd80f934-2652-4a40-b53e-dfb785d454b7" />

Fonte: Autores.

## 5.4-Wireframe

### 5.4.1-Modelo Página ADM (Dark)

Imagem 14 - Wireframe Página ADM padrão

<img width="900" alt="Wireframe Página ADM padrão" src="https://github.com/user-attachments/assets/9f5945a5-a0c9-4689-a08f-f4a569c9bd17" />

Fonte: Autores.

## 5.5-Modelo de Navegação

Imagem 15 - Modelo de Navegação

<img width="2410" height="969" alt="Frame 2" src="https://github.com/user-attachments/assets/2741f1f8-5357-4c65-b979-e245228a2769" />

Fonte: Autores.

# 6-Protótipo

## 6.1-Página Principal (Dark)

Imagem 16 - Brand-Hero

<img width="1920" height="1200" alt="Brand-Hero" src="https://github.com/user-attachments/assets/fb66c9a6-e27c-4de1-adf3-01c7d7fba0ff" />

Fonte: Autores.

Imagem 17 - Brand-Planos

<img width="1920" height="1200" alt="Brand-Planos" src="https://github.com/user-attachments/assets/06c5feeb-ffb7-42b6-974f-de897a3a0b18" />

Fonte: Autores.

## 6.2-Sistema Financeiro

Imagem 18 - Página Receitas

<img width="1920" height="1200" alt="Pagina-Receitas" src="https://github.com/user-attachments/assets/d6532504-3986-47f0-a0b8-2f80ba64e992" />

Fonte: Autores.

Imagem 19 - Página Receitas Tema Claro

<img width="1920" height="1200" alt="Pagina-Receitas-Light" src="https://github.com/user-attachments/assets/1dda95e0-78dc-41c4-9844-e7245d46be62" />
Fonte: Autores.

## 6.3-Link do Figma
https://www.figma.com/design/IBaVFkxqLwspxBMtnUBCyK/H%C3%BAmus_Prototype?node-id=0-1&t=JqQmjEeGkf0BhI6R-1

# 7-Aplicação
O processo começou com a refatoração do projeto para organizar o que tínhamos feito no primeiro semestre.

Após isso o projeto foi sendo adequado ao modelo Model View Controller (MVC).

Novas telas foram feitas, agora seguindo o padrão de código estabelecido pelo grupo.

Imagem 20 - Página de Planos

<img width="1533" height="818" alt="Captura de tela 2026-11-17 033540" src="https://github.com/user-attachments/assets/7db270db-54a4-47c8-93ff-fcedd8658aac" />


Fonte: Autores.

Foi esquematizado como seria feito o registro dos dados no sistema, e como os formulários se comportariam.

Também pensamos focamos na implementação de modais para funções que não necessariamente demandariam uma página nova, como por exemplo, a edição de planos, e a visualização de dados complexos.

Imagem 21 - Página de Planos com Modal de Cadastro

<img width="1533" height="812" alt="Captura de tela 2026-11-17 033725" src="https://github.com/user-attachments/assets/28a4f7db-0b64-403a-8679-613543394e68" />

Fonte: Autores.

Além de qual seria a melhor forma para apresentar os dados ao Usuário.

O desenvolvimento ficou com prazo bem apertado, principalmente considerando a quantidade de membros que realmente participaram no desenvolvimento do sistema nesse semestre. Por conta disso, muitas funcionalidades que seriam implementadas agora tiveram que ser cortadas.

Como por exemplo, o cadastro de Clientes-PJ. Que teve sua implementação cortada, sendo mantido apenas o de Clientes PF.

Imagem 22 - Cadastro de Clientes

<img width="1508" height="806" alt="Captura de tela 2026-11-17 035518" src="https://github.com/user-attachments/assets/dea49871-1e5f-4603-a2e7-808d7676b441" />

Fonte: Autores.

A criação do BackEnd (server-side) foi feito de forma relativamente tranquila, entretanto, como dito anteriormente, com a necessidade de cortes para conseguir se adequar ao tempo de desenvolvimento e ao prazo limite.

Link do Github: https://github.com/LucasSalimAli/SOHLO

# 8-Banco-de-Dados

Imagem 23 - Modelo Banco de Dados

<img width="1450" height="891" alt="S O H L O_2026-11-17T06_59_42 725Z" src="https://github.com/user-attachments/assets/97a59256-3577-4fdb-b49b-3ac0297e042d" />


Fonte: Autores.

# 9-Considerações-Finais

O Desenvolvimento do projeto foi feito quase que inteiramente por uma pessoa. Desde a criação de diagramas, a documentação e a codificação e desenvolvimento do projeto em si.

Muitas coisas não correram como o planejado, muitas features tiveram que ser cortadas, e muitas noites foram perdidas.

Eu (Lucas) acredito que a maior dificuldade foi a falta de comprometimento do grupo com a questão do PI. Sendo que ninguém ia atrás sozinho das coisas que poderiam fazer. Mal perguntavam algo sobre o andamento do projeto, e por conta disso, tive que desenvolver tudo sozinho. De documentação a Implementação do Código, Pesquisa de ferramentas a Diagramas, além de toda a parte do Banco de Dados, tudo foi feito por mim. Por conta disso, peço desculpas explicitamente para todos, pois não acredito que esse semestre o PI esteja em sua melhor forma.

# Referências-Bibliográficas

Ícones -
- https://icons.getbootstrap.com/

Imagens -
- Húmus Compostagem
- https://gemini.google.com/

Fontes Tipográficas -
- https://www.dafontfree.io/
- https://fonts.google.com/

Sistemas Inspirados -
- https://www.nationalparks.org/?utm_source=tailwindcss
- https://www.mintlify.com/?utm_source=tailwindcss
- https://pt.ubunlog.com/interface-da-web-de-cockpit-para-servidores-ubuntu-20-04/

Ferramentas Utilizadas -
- https://www.figma.com
- https://code.visualstudio.com
- https://www.drawdb.app
- https://github.com
- https://claude.ai/
- https://www.canva.com/
