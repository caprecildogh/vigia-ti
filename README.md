# VIGIA-TI

O **VIGIA-TI** é um catálogo integrado de sistemas e ativos de TI que ajuda uma instituição a conhecer suas ferramentas, identificar duplicidades e decidir onde reduzir custos, retrabalho e riscos.

O projeto foi desenvolvido no contexto da disciplina de Governança de TI, com foco no problema de sistemas e planilhas mantidos de forma isolada pelos setores de uma instituição de ensino.

## Objetivo

Concentrar em uma base única as informações sobre sistemas, softwares, equipamentos e planilhas, relacionando finalidade, setor, responsável, custos, contratos, integrações e tipos de dados tratados. Com essa visão, a TI e os gestores conseguem avaliar o que manter, migrar, unificar ou desativar.

## O que resolve

- **Falta de inventário centralizado:** reúne ferramentas e responsáveis em um catálogo pesquisável.
- **Dados duplicados e inconsistentes:** diferencia a fonte oficial das cópias paralelas usadas pelos setores.
- **Retrabalho invisível:** transforma as horas semanais de redigitação em horas e custo anual estimado.
- **Desperdício financeiro:** evidencia ferramentas redundantes e licenças contratadas sem uso.
- **Ferramentas sem avaliação da TI:** registra a situação de homologação e os controles de segurança declarados.
- **Contratos sem acompanhamento:** apresenta fornecedores, valores e prazos de vencimento.

Por exemplo, quando uma planilha da Secretaria repete os dados do sistema acadêmico, o VIGIA-TI permite registrar essa sobreposição, estimar o esforço de redigitação e acompanhar um plano de unificação.

## Funcionalidades

| Área | Recursos |
| --- | --- |
| Visão Geral | Indicadores de ferramentas ativas, custo anual, retrabalho, duplicidades e alertas de privacidade; resumo adaptado ao perfil conectado. |
| Catálogo | Cadastro, consulta, edição e exclusão de ativos conforme as permissões; filtros por setor, origem do dado, situação, homologação, risco e categoria. |
| Economia | Identificação de sobreposições, simulador de economia, acompanhamento de planos de unificação, quadro de decisão e identificação de licenças ociosas. |
| Segurança e Mapa | Mapa de conexões, dispersão de dados, ferramentas aguardando avaliação, controles de segurança e histórico de alterações. |
| Contratos | Consulta de contratos e fornecedores, custos e alertas de vencimento. |
| Acessos | Gestão de usuários, solicitações de cadastro, status das contas e matriz de permissões por perfil, disponível ao gestor de TI. |

A interface também oferece exportação CSV, impressão, temas claro e escuro, ajuste do tamanho da fonte e menu lateral recolhível no desktop.

### Perfis de acesso

- Gestor de TI.
- Administração.
- Setor financeiro.
- Responsável pelo sistema.

As ações disponíveis dependem das permissões de cada perfil. As regras são verificadas também pela API.

### Estimativas e dados de demonstração

O cálculo de retrabalho utiliza **48 semanas por ano** e **R$ 32 por hora**, parâmetros definidos no código. As projeções do simulador representam oportunidades estimadas, não economia já realizada.

O sistema registra os tipos de dados tratados e os controles informados para cada ferramenta. A avaliação de risco LGPD é uma classificação baseada nesses registros, não uma auditoria automática dos sistemas externos. O catálogo não substitui nem sincroniza automaticamente os sistemas inventariados.

## Tecnologias

- HTML, CSS e JavaScript no frontend.
- Node.js com servidor HTTP e API próprios.
- SQLite pelo módulo nativo `node:sqlite`.
- Autenticação por token e senhas protegidas com `scrypt`.
- Ícones Phosphor Regular e fonte Manrope hospedada localmente.

## Como executar

Requisito: **Node.js 22.5 ou superior**, conforme o `package.json`.

No PowerShell:

```powershell
git clone https://github.com/caprecildogh/vigia-ti.git
Set-Location vigia-ti
npm.cmd install
npm.cmd start
```

Abra **http://localhost:8080**. O banco é criado e preenchido com dados de exemplo na primeira execução.

Para utilizar outra porta:

```powershell
$env:PORT = "8081"
npm.cmd start
```

### Acesso de demonstração

A tela de entrada oferece botões para os perfis demonstrativos. Também é possível entrar com:

| Perfil | E-mail | Senha de demonstração |
| --- | --- | --- |
| Gestor de TI | `victor@vigiati.edu.br` | `123456` |
| Administração | `diretoria@vigiati.edu.br` | `123456` |
| Setor financeiro | `carla@vigiati.edu.br` | `123456` |
| Responsável pelo sistema | `marta@vigiati.edu.br` | `123456` |

Essas contas são destinadas à demonstração local. Os dados persistem em `data/vigiati.db`; essa pasta está fora do versionamento. O botão **Restaurar Exemplo** recria o catálogo e os planos demonstrativos e deve ser usado com atenção às alterações realizadas.

## Organização

```text
assets/          Logo, fontes e recursos visuais
css/styles.css   Estilos, temas e responsividade
js/app.js        Interface, navegação e consumo da API
js/data.js       Estruturas, cálculos e dados de referência do frontend
server/auth.js   Senhas e tokens de autenticação
server/db.js     Persistência, permissões e dados iniciais
server.js        Servidor HTTP e rotas da API
index.html       Estrutura das telas e formulários
```

## Documentação complementar

- [Planejamento do projeto](DOCUMENTO_PLANEJAMENTO_ATUALIZADO.md).
- [Documento de avaliação](DOCUMENTO_AVALIACAO_2_UNINASSAU.md).
- [Diretrizes visuais](DESIGN.md).
