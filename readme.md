# 🦫 Capi Informe

Planilha em Excel desenvolvida para organizar, centralizar e facilitar o preenchimento dos dados necessários para a declaração do Imposto de Renda de Pessoa Física (IRPF). Com um visual renovado em tons de café, terracota e cobre — e a ilustre presença da capivara —, ela mantém a praticidade de um painel interativo para o controle anual de documentos, saldos e receitas.

---

## ✨ Funcionalidades

* **Navegação interativa:** barra lateral fixa e botões **PRÓXIMO ->** / **<- ANTERIOR** para transitar entre as etapas sem precisar clicar nas guias inferiores.
* **Cálculo automático de patrimônio:** soma automática dos saldos informados nas contas bancárias (`=SUM(D11,D16,D21)`).
* **Validação de dados (listas suspensas):**
  * Campos de sim/não (`SIM`, `NÃO`) nos dados do titular.
  * Lista completa de bancos cadastrados na aba oculta `TABELAS` (`A2:A51`).
  * Categorização de entradas (`HOLERITE`, `CNPJ`, `FREELANCE`).
* **Tabela estruturada com filtros:** registro de entradas mês a mês com filtro automático em `NOTAS`.
* **Máscaras de formatação:** CPF, CEP, telefone/celular, valores em reais (`R$`) e datas.
* **Proteção de planilha:** as áreas de layout e fórmulas ficam protegidas, permitindo edição apenas nos campos de preenchimento.

---

## 🗂️ Estrutura das Abas

| Aba | Descrição |
| :--- | :--- |
| **`TITULAR`** | Cadastro dos dados pessoais do contribuinte, endereço, contatos, e-mail e perguntas rápidas (alterações da entrega anterior, dependente cônjuge e residente no exterior). |
| **`INFORMES`** | Controle dos informes de rendimentos bancários (até 3 bancos), com seleção da instituição, valor atual, referência do anexo e **totalizador automático**. |
| **`NOTAS`** | Tabela estruturada de **Entradas** para lançamento de notas bancárias, extratos ou holerites mês a mês (Data, Categoria e Valor). |
| **`TABELAS`** *(oculta)* | Base de apoio contendo a lista de bancos utilizada nas validações da aba `INFORMES`. |

---

## 🚀 Como usar

1. Baixe o arquivo `capi_informe_planilha-v3.xlsx` neste repositório.
2. Abra a planilha no **Microsoft Excel** (recomendado para manter todos os recursos visuais, validações e hiperlinks funcionando perfeitamente).
3. Comece pela aba **`TITULAR`** preenchendo os campos em destaque (cor creme).
4. Use os botões de navegação para avançar para **`INFORMES`** e **`NOTAS`** e registrar seus saldos e entradas.
5. Ao final, utilize a planilha consolidada como guia rápido na hora de preencher a declaração.

---

## 🎨 Identidade Visual

* **Tema:** Capi Informe (paleta baseada em espresso `#1D140C`, madeira `#463223` / `#694D35`, terracota `#A85228`, cobre `#CD6631` e creme `#F2EAE0`).
* **Créditos:** Layout original inspirado no projeto *Lion App (System by DIO)*, adaptado e personalizado.

---

## 📬 Contato

* **LinkedIn:** [Tiago Rodrigues Plum Ferreira](https://www.linkedin.com/in/tiago-rodrigues-plum-ferreira/)