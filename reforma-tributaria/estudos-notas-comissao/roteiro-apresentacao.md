# Roteiro da apresentação: notas de comissão na reforma (2027)

Corretora de seguros e venda de consórcio. Roteiro feito em 30/11/2026 a partir dos estudos desta pasta.

---

## Instruções para o Claude Code

1. Gere **um único arquivo HTML autocontido**: `apresentacao-notas-comissao-2027.html`, nesta mesma pasta (`reforma-tributaria/estudos-notas-comissao/`). CSS e JavaScript dentro do arquivo, sem bibliotecas, CDN ou fontes externas (use fontes do sistema).
2. **Slides em 16:9**, um por tela, navegáveis por teclado: seta direita, espaço e PageDown avançam; seta esquerda e PageUp voltam; Home e End vão ao início e ao fim. Mostre "n / total" num canto e uma barra fina de progresso. Clique na metade direita da tela avança, na esquerda volta.
3. **Notas do apresentador**: escondidas por padrão; a tecla **N** mostra e esconde uma faixa com a nota do slide atual.
4. **Visual sóbrio**: fundo claro, um azul-escuro como cor principal, cinza para textos de apoio. Números grandes e legíveis de longe. Nada de animação além de uma transição simples entre slides.
5. **Selos de status**, iguais aos dos estudos: amarelo = "interpretação nossa"; vermelho = "a confirmar"; cinza = "já existia"; azul = "novo da reforma". Tudo que o roteiro marca como [A CONFIRMAR] ou [INTERPRETAÇÃO] aparece com o selo.
6. **Tudo em português do Brasil**, valores no formato R$ 1.234,56 e percentuais com vírgula.
7. **Não invente números, artigos ou códigos.** Use só o que está neste roteiro e nos arquivos de fonte abaixo. Se algo faltar, escreva "a confirmar" no slide em vez de completar.
8. Depois de gerar, abra o HTML no navegador e confira: todos os slides aparecem, as setas funcionam, nenhum texto corta, e os totais batem com as tabelas deste roteiro.

**Arquivos de fonte (mesma pasta):**
- `corretora/estudo-comissao-corretagem.md` e `corretora/modelo-dps-comissao-corretagem-2027.xml`
- `consorcio/estudo-comissao-consorcio.html` e `consorcio/modelo-dps-comissao-consorcio-2027.xml`
- DANFSe em PDF de cada um (limpo e com campos destacados), só para referência visual. Não precisa embutir os PDFs.

Todos os modelos de nota são **fictícios, sem valor fiscal**. Diga isso no rodapé dos slides que mostram nota ou XML.

---

## Roteiro slide a slide

### Slide 1. Título

- **Mensagem:** Como ficam as notas de comissão da corretora e do consórcio a partir de 2027.
- **Conteúdo:**
  - Título: "Notas de comissão na reforma tributária"
  - Subtítulo: "Corretagem de seguros e venda de consórcio: o que muda em 2027"
  - Linha de rodapé: "Grupo Saga · Área Fiscal · estudo de 28 a 30/11/2026"
- **Visual:** capa limpa, título grande, faixa na cor principal.
- **Nota do apresentador:** Dois casos parecidos, mesma regra de fundo. Vou mostrar a lei, a conta, a nota e o que ainda falta confirmar.

### Slide 2. Objetivo e público

- **Mensagem:** Alinhar TI, jurídico e consultoria sobre o que precisa estar pronto para emitir essas notas em 2027.
- **Conteúdo:**
  - Objetivo: mostrar a regra, o cálculo e os campos novos da nota; listar o que falta decidir.
  - Público: TI/sistema (emissão da NFS-e), jurídico (contratos de comissão), consultoria (confirmar interpretações).
  - Fora do escopo: retenções de IR e CSLL (seguem a regra atual, não foram simuladas).
- **Visual:** três cartões lado a lado, um por público, com o que cada um leva da reunião.
- **Nota do apresentador:** No fim tem uma lista de pendências com responsável. A ideia é sair daqui com dono para cada uma.

### Slide 3. O que muda em 2027

- **Mensagem:** A nota continua sendo NFS-e com ISS, mas passa a levar IBS e CBS de 8,85%, calculados por fora.
- **Conteúdo:**
  - Corretagem de seguros e intermediação de consórcio são **serviços financeiros** e entram no **regime específico** (LC 214, arts. 182 e 183).
  - Alíquota somada IBS + CBS: **10,85% em 2027-28**; como o ISS ainda existe, cai 2 pontos: **8,85%** (art. 233, § 10).
  - **Por fora:** a base exclui IBS, CBS e ISS; o imposto é somado ao valor da nota (art. 233, § 9º).
  - PIS e COFINS deixam de existir em 2027.
  - Escada da alíquota efetiva (soma menos o desconto do ISS), igual para os dois casos:

    | Ano | Soma IBS+CBS | Desconto ISS | Efetiva |
    | --- | --- | --- | --- |
    | 2027 | 10,85% | 2,00 | 8,85% |
    | 2028 | 10,85% | 2,00 | 8,85% |
    | 2029 | 11,00% | 1,80 | 9,20% |
    | 2030 | 11,15% | 1,60 | 9,55% |
    | 2031 | 11,30% | 1,40 | 9,90% |
    | 2032 | 11,50% | 1,20 | 10,30% |
    | 2033 | 12,50% | 0 (sem ISS) | 12,50% |

- **Visual:** gráfico de barras horizontais (escada) de 2027 a 2033, com o 8,85% de 2027 em destaque.
- **Nota do apresentador:** 2026 é ano de teste (CBS 0,9% e IBS 0,1%). A divisão entre CBS e IBS a partir de 2029 ainda depende de ato que vai divulgar as alíquotas.

### Slide 4. Corretora: quem é quem na nota

- **Mensagem:** A corretora emite, a seguradora é tomadora e o segurado deve aparecer na nota para garantir o crédito dele.
- **Conteúdo:**
  - **Prestadora (emite):** corretora própria da Saga. Regime específico (art. 182, XV, e art. 183, § 1º, XXVIII).
  - **Tomadora (paga a comissão):** a seguradora. Desconta da base dela a comissão paga ao corretor (art. 223, II, c).
  - **Destinatário (quadro novo):** o segurado da apólice. Crédito do segurado empresa só existe se o corretor identificar quem contratou (art. 228, § 2º). Usar o campo `dest` para isso é [INTERPRETAÇÃO] e [A CONFIRMAR].
  - **Uma nota por apólice:** recomendação do guia da Fenacor (fonte do setor, não é norma).
- **Visual:** diagrama de três caixas (Corretora → Seguradora, com seta para Segurado), igual ao do estudo do consórcio.
- **Nota do apresentador:** O ponto sensível é o segurado. Sem ele na nota, o cliente empresa perde o crédito.

### Slide 5. Corretora: cálculo com exemplo

- **Mensagem:** Numa comissão de R$ 2.000, a nota sai com R$ 168,15 de IBS/CBS por fora e total de R$ 2.168,15.
- **Conteúdo:** (ISS de 5% é hipótese do modelo)

  | Linha | Valor | Como |
  | --- | --- | --- |
  | Comissão (vServ) | R$ 2.000,00 | valor da operação (art. 228) |
  | ISS 5% [A CONFIRMAR] | R$ 100,00 | continua até 2032, item 10.01 |
  | Base do IBS/CBS | R$ 1.900,00 | sem o ISS (art. 233, § 9º) |
  | CBS 8,75% [A CONFIRMAR] | R$ 166,25 | 10,85 − 2 (ISS) − 0,1 (IBS) |
  | IBS 0,05% UF + 0,05% município | R$ 1,90 | R$ 0,95 + R$ 0,95 |
  | Total da nota | R$ 2.168,15 | comissão + IBS/CBS |

  - Aviso no slide: "ISS de 5% é hipótese. Em Goiânia a corretagem paga 2%, e no DF o efetivo também é 2% (5% sobre 40% da base, fonte LegisWeb). O modelo ainda não foi recalculado."
- **Visual:** tabela de cálculo com a linha do total em destaque; ao lado, um número grande "R$ 168,15".
- **Nota do apresentador:** A lei tira o ISS da base e também reduz a alíquota por causa do ISS. Pela letra da lei os dois descontos valem juntos, mas é ponto para a consultoria confirmar.

### Slide 6. Corretora: campos novos do XML

- **Mensagem:** A DPS ganha o grupo IBSCBS e o quadro do destinatário; o resto da nota fica como hoje.
- **Conteúdo:**

  | Campo (tag) | Valor no modelo | Situação |
  | --- | --- | --- |
  | `cTribNac` | 100102 (corretagem de seguros) | já existia |
  | `cNBS` | 1.0906.11.00 | já existia, [A CONFIRMAR] |
  | `indDest` / `dest` | 1 / segurado da apólice | novo, [INTERPRETAÇÃO] |
  | `finNFSe` / `indFinal` | 0 / 0 | novo |
  | `cIndOp` | código do Anexo VII | novo, [A CONFIRMAR] |
  | `indDoacao` | 0 | novo |
  | `CST` / `cClassTrib` | 010 / 010002 | novo, [A CONFIRMAR] |
  | ISS (`tribMun`) | 5%, não retido | já existia, alíquota [A CONFIRMAR] |

  - O sistema da NFS-e calcula sozinho: `vBC`, `pCBS`, `pIBSUF`, `pIBSMun`, `vCBS`, `vIBSTot`, `vTotNF`.
  - Alternativa ao 010002: o 820007 (só informativo, sem alíquota e sem crédito). Para a corretora o 010002 parece o certo, mas nenhuma norma confirma.
- **Visual:** tabela com selos de status; à direita, um trecho curto do XML (só o grupo `IBSCBS`, copiado de `corretora/modelo-dps-comissao-corretagem-2027.xml`).
- **Nota do apresentador:** Para TI: o grupo IBS/CBS já está em produção desde 05/01/2026, opcional, mas quando enviado já é validado. Dá para testar antes de 2027.

### Slide 7. Corretora: base legal

- **Mensagem:** A regra vem toda da LC 214; a parte da nota vem das notas técnicas da NFS-e.
- **Conteúdo:**
  - LC 214, art. 182, XV, e art. 183, § 1º, XXVIII: corretagem de seguros no regime específico.
  - Art. 228, caput: base é a comissão. § 2º: crédito do segurado exige identificação.
  - Art. 223, II, c: seguradora deduz a comissão da base dela.
  - Art. 233: 10,85% em 2027-28; § 9º base sem IBS, CBS e ISS; § 10 menos 2 pontos com ISS.
  - NT 004 v2.00 e NT 005 v1.1 (leiaute do grupo IBS/CBS); NT 009 v1.01 (destinatário e rejeição do item 2.10).
- **Visual:** lista com o número do artigo em negrito à esquerda e a frase à direita.
- **Nota do apresentador:** Atenção ao item 2.10 da NT 009: a nota é rejeitada se o município do tomador ou do destinatário não bater com o cadastro do CNPJ ou CPF.

### Slide 8. Consórcio: quem é quem na nota

- **Mensagem:** A concessionária emite, a administradora é tomadora e o consorciado vai identificado na nota.
- **Conteúdo:**
  - **Prestadora (emite):** a concessionária, como intermediária de consórcio no regime específico (arts. 182, XV, e 183, § 2º, VI). Enquadramento é [INTERPRETAÇÃO].
  - **Tomadora (paga a comissão):** a administradora de consórcio. Deduz a comissão da própria base (art. 204, § 1º) e precisa de nota individualizada por operação (Decreto 12.955, art. 299, § 1º).
  - **Destinatário (quadro novo):** o consorciado. Se for empresa do regime regular, toma crédito (art. 206, § 2º), só se a nota o identificar (Decreto 12.955, art. 301, § 2º).
- **Visual:** mesmo diagrama de três caixas do slide 4, com os papéis do consórcio.
- **Nota do apresentador:** A estrutura é a mesma da corretora. Muda quem paga e quem é o cliente final.

### Slide 9. Consórcio: cálculo com exemplo

- **Mensagem:** Numa comissão de R$ 3.000, a nota sai com R$ 252,24 de IBS/CBS por fora e total de R$ 3.252,24.
- **Conteúdo:** (ISS de 5% é hipótese do modelo)

  | Item | Valor | Como |
  | --- | --- | --- |
  | Comissão | R$ 3.000,00 | valor da operação (art. 206) |
  | ISS 5% [A CONFIRMAR] | R$ 150,00 | continua até 2032 |
  | Base do IBS/CBS | R$ 2.850,00 | sem o ISS (art. 233, § 9º) |
  | CBS 8,75% [A CONFIRMAR] | R$ 249,38 | 10,85 − 2 (ISS) − 0,1 (IBS) |
  | IBS 0,05% UF + 0,05% município | R$ 2,86 | art. 344 |
  | Total da NFS-e | R$ 3.252,24 | comissão + IBS/CBS por fora |

- **Visual:** mesma tabela do slide 5, com número grande "R$ 252,24" ao lado.
- **Nota do apresentador:** A divisão 8,75% CBS e 0,1% IBS é conta nossa até sair o ato com as alíquotas do setor financeiro.

### Slide 10. Consórcio: campos do XML e base legal

- **Mensagem:** Mesmo grupo IBSCBS da corretora; o que muda é o código do serviço, que ainda precisa ser confirmado.
- **Conteúdo:**

  | Campo (tag) | Valor no modelo | Situação |
  | --- | --- | --- |
  | `toma` | administradora de consórcio | já existia |
  | `indDest` / `dest` | 1 / consorciado (CNPJ ou CPF) | novo, [INTERPRETAÇÃO] |
  | `cTribNac` | 100202 (10.02.02, contratos quaisquer) ou 100901 se a Saga usa representação | [A CONFIRMAR] |
  | `cNBS` | não achada para consórcio; opcional no 010002 | [A CONFIRMAR] |
  | `xDescServ` | grupo, cota e consorciado | [INTERPRETAÇÃO] |
  | `CST` / `cClassTrib` | 010 / 010002 | novo, [A CONFIRMAR] |
  | `cIndOp` | Anexo VII da NT 009, não lido | [A CONFIRMAR] |
  | `indFinal` / `indDoacao` | 0 / 0 | novo |

  - Base legal resumida: LC 214, arts. 182 (VII e XV), 183 (§ 1º, XII, e § 2º, VI), 189, 204 (§ 1º), 206 (e § 2º), 233, 344 e 347; Decreto 12.955, arts. 299 e 301, § 2º.
- **Visual:** tabela com selos à esquerda (2/3 da largura) e a base legal numa coluna estreita à direita.
- **Nota do apresentador:** Risco prático: a tabela não oficial liga o item 10.02 ao cClassTrib 000001 e ao 820007, não ao 010002. Se o emissor recusar a combinação, precisa de consulta.

### Slide 11. Corretora x consórcio lado a lado

- **Mensagem:** As duas notas seguem a mesma regra; as diferenças estão em quem paga, no código do serviço e no exemplo.
- **Conteúdo:**

  | | Corretora de seguros | Venda de consórcio |
  | --- | --- | --- |
  | Quem emite | Corretora da Saga | Concessionária |
  | Tomador | Seguradora | Administradora |
  | Destinatário | Segurado da apólice | Consorciado |
  | Regime | Específico financeiro | Específico financeiro |
  | Artigos-chave | 182 XV, 183 § 1º XXVIII, 223, 228, 233 | 182 XV, 183 § 2º VI, 204, 206, 233 |
  | Código do serviço | 100102 (item 10.01) | 100202 ou 100901 [A CONFIRMAR] |
  | NBS | 1.0906.11.00 [A CONFIRMAR] | não achada [A CONFIRMAR] |
  | CST / cClassTrib | 010 / 010002 | 010 / 010002 |
  | Alíquota 2027 | 8,85% por fora | 8,85% por fora |
  | Exemplo | R$ 2.000 → nota R$ 2.168,15 | R$ 3.000 → nota R$ 3.252,24 |

- **Visual:** tabela de duas colunas; linhas iguais em cinza claro, linhas diferentes em destaque.
- **Nota do apresentador:** Se o sistema resolver um caso, resolve quase todo o outro. Vale tratar como um projeto só.

### Slide 12. Hoje x 2027 em valores

- **Mensagem:** Hoje o PIS/COFINS vai embutido na comissão; em 2027 o IBS/CBS vai destacado e somado à nota, e o contrato precisa dizer quem paga.
- **Conteúdo:**
  - **Consórcio, comissão de R$ 3.000:**
    - Hoje (concessionária no lucro real): PIS/COFINS de 9,25% por dentro = **R$ 277,50**.
    - 2027: IBS/CBS por fora = **R$ 252,24**, nota de **R$ 3.252,24**.
  - **Corretora, comissão de R$ 2.000:**
    - Hoje: o estudo não calculou o PIS/COFINS atual da corretora. [A CONFIRMAR] com o regime dela.
    - 2027: IBS/CBS por fora = **R$ 168,15**, nota de **R$ 2.168,15**.
  - Por dentro x por fora: hoje o tributo sai da comissão; em 2027 ele é cobrado a mais do tomador, se o contrato permitir. [A CONFIRMAR] em cada contrato.
- **Visual:** duas barras empilhadas por caso (Hoje x 2027), comissão em cinza e tributo em azul. No caso da corretora, a barra "Hoje" fica tracejada com o texto "a calcular".
- **Nota do apresentador:** Não comparar só os valores: a diferença principal é quem arca com o tributo. Isso é tema do jurídico com cada seguradora e administradora.

### Slide 13. Pendências: o que falta confirmar

- **Mensagem:** São dez pontos em aberto; nenhum impede o desenho, mas todos precisam de resposta antes de 2027.
- **Conteúdo:** (todos com selo "a confirmar")
  1. cClassTrib 010002 para os dois casos; no consórcio, se o emissor aceita com o item 10.02.
  2. NBS da corretagem (1.0906.11.00 veio de buscador não oficial) e NBS do consórcio (não achada). Conferir no Anexo VIII.
  3. Código cIndOp do Anexo VII (não lido) e leiaute completo dos Anexos VI, VII e VIII.
  4. Uso do campo `dest` para o segurado e o consorciado.
  5. Data em que o grupo IBS/CBS vira obrigatório em 2027 (a NT 005 diz "data a divulgar").
  6. ISS fora da base e redução de 2 pontos ao mesmo tempo (art. 233, §§ 9º e 10).
  7. Alíquota de ISS de cada município (modelo usa 5%; Goiânia e DF dão 2% para corretagem).
  8. Quem arca com o IBS/CBS por fora em cada contrato de seguradora e de administradora.
  9. Consórcio: código de serviço usado hoje (10.02 ou 10.09), estorno de comissão quando o consorciado desiste, consorciado pessoa física (sugestão: identificar sempre) e momento do fato gerador.
  10. Divisão 8,75% CBS e 0,1% IBS até sair o ato com as alíquotas do setor financeiro.
- **Visual:** lista numerada em duas colunas, cada item com selo vermelho.
- **Nota do apresentador:** O mais urgente para TI é o 1: se o emissor recusar o 010002, muda o desenho da nota.

### Slide 14. Próximos passos e responsáveis

- **Mensagem:** Cada pendência tem um dono; TI já pode testar, porque o grupo IBS/CBS está no ar desde janeiro de 2026.
- **Conteúdo:**

  | Responsável | O que fazer | Pendências |
  | --- | --- | --- |
  | TI / sistema | Incluir o grupo IBSCBS e o quadro do destinatário na DPS; testar em homologação o 010002 com os códigos 100102 e 100202 | 1, 3, 4 |
  | Jurídico | Rever contratos de comissão com seguradoras e administradoras: quem arca com o IBS/CBS por fora; regra de estorno | 8, 9 |
  | Consultoria | Confirmar cClassTrib, NBS, cIndOp, uso do `dest`, base sem ISS com redução e data de obrigatoriedade | 1 a 6, 10 |
  | Fiscal (Saga) | Levantar ISS de cada município e o código de serviço usado hoje; recalcular os exemplos com a alíquota real | 7, 9 |

  - Prazo: [A DEFINIR] na reunião.
- **Visual:** tabela com uma cor por responsável.
- **Nota do apresentador:** Combinar prazos aqui. O mais longo deve ser o jurídico, porque depende das contrapartes.

### Slide 15. Encerramento

- **Mensagem:** Mesma regra para as duas notas: 8,85% por fora em 2027, com o cliente final identificado.
- **Conteúdo:**
  - Três frases-resumo:
    - "Corretagem e consórcio entram no regime específico financeiro."
    - "IBS/CBS de 8,85% por fora em 2027-28, sobre a comissão sem o ISS."
    - "Identificar o segurado ou o consorciado na nota garante o crédito dele."
  - Linha final: "Arquivos e modelos de nota: pasta reforma-tributaria/estudos-notas-comissao."
  - Rodapé: "Modelos fictícios, sem valor fiscal."
- **Visual:** fundo na cor principal, texto claro, as três frases em destaque.
- **Nota do apresentador:** Abrir para perguntas e fechar a lista de donos e prazos.
