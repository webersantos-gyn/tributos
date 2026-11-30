# Corretora da Saga: nota de comissão de seguros na reforma (NFS-e)

Atualizado em Nov 28, 2026. Estudo para a corretora própria da Saga, que recebe comissões das seguradoras.

## 1. Resumo em uma linha

A partir de 2027 a nota de comissão continua sendo NFS-e com ISS, e passa a levar o grupo IBS/CBS: código 010002 (CST 010), alíquota somada de 8,85% por fora, calculada sobre a comissão sem o ISS.

## 2. O que a lei diz (LC 214/2025, texto compilado com a LC 227/2026)

- **Regime:** corretagem de seguros é serviço financeiro (art. 182, XV) e o corretor está no regime específico (art. 183, §1º, XXVIII).
- **Base:** o valor da operação, ou seja, a comissão (art. 228, caput).
- **Alíquota somada IBS+CBS:** 10,85% em 2027 e 2028 (art. 233). Como o ISS ainda existe, cai 2 pontos (art. 233, §10): fica **8,85%** em 2027-28, 9,20% em 2029, e segue a escada até 2032.
- **Por fora:** o imposto não entra na própria base, e a base exclui IBS, CBS e ISS (art. 233, §9).
- **Seguradora:** desconta da base dela a comissão paga ao corretor (art. 223, II, c).
- **Crédito do segurado empresa:** só existe se o corretor identificar quem contratou e quem é o destinatário (art. 228, §2º). Isso pesa na hora de montar a nota.
- **ISS:** continua até 2032, item 10.01 da LC 116.

## 3. Como a nota deve ser emitida

- **Documento:** NFS-e no padrão nacional (DPS), com o grupo IBSCBS preenchido.
- **Quem é o tomador:** a seguradora que paga a comissão.
- **Uma nota por apólice:** recomendação do guia da Fenacor (fonte do setor, não é norma). Ajuda a identificar o segurado em cada nota, que é o que a lei exige para o crédito.
- **Segurado na nota:** o leiaute tem o campo de destinatário diferente do tomador (indDest e grupo dest). Minha leitura é que o segurado vai aí. Nenhuma norma diz isso com essas palavras; confirmar com a consultoria.
- **Valor por fora:** a partir de 2027 o total da nota soma IBS e CBS ao valor líquido (vTotNF = vLiq + vCBS + vIBSTot, NT 004).

## 4. Campos do XML que teremos que incluir

Caminho do grupo: NFSe/infNFSe/DPS/infDPS/IBSCBS. Leiaute pelas NT 004 v2.00 e NT 005 v1.1 da NFS-e Nacional.

| Campo (tag) | Para que serve | O que preencher na corretora |
| --- | --- | --- |
| cTribNac | Código do serviço nacional | 100102 (agenciamento, corretagem ou intermediação de seguros) |
| cNBS | Código NBS do serviço | 1.0906.11.00, corretagem de seguros exceto saúde (não confirmado em fonte oficial) |
| finNFSe | Tipo da nota | 0 = nota normal |
| indFinal | Venda a consumidor final? | 0 = não, a seguradora é empresa |
| cIndOp | Indicador da operação (Anexo VII) | Código do Anexo VII, ainda não conferido |
| indDest | Destinatário é o mesmo do tomador? | 1 = diferente, para levar o segurado (leitura minha) |
| dest (CNPJ ou CPF, xNome, end, email) | Dados do destinatário | Dados do segurado da apólice (leitura minha) |
| gIBSCBS / CST | Situação tributária | 010 (alíquotas uniformes do setor financeiro) |
| gIBSCBS / cClassTrib | Classificação tributária | 010002, operações do serviço financeiro, com crédito para o adquirente |
| cCredPres | Crédito presumido | Não preencher |
| gDif, gReeRepRes, gDedRedIBSCBS | Diferimento, repasses e deduções | Não usar. O repasse que existe é só para corretor de imóveis |
| vISSQN e demais campos de ISS | ISS municipal | Continuam como hoje |

Campos que o sistema calcula sozinho (não vão na DPS): vBC, pIBSUF, pIBSMun, pCBS, vIBSUF, vIBSMun, vIBSTot, vCBS e vTotNF.

**Alternativa ao 010002:** existe o 820007 (informações de serviços financeiros em documento específico), que é só informativo, sem alíquota e sem crédito para quem paga. Para a corretora o 010002 parece o certo, mas nenhuma norma confirma a escolha.

## 5. Exemplo: comissão de R$ 2.000 em 2027

Supondo ISS de 5% (a alíquota real depende do município da corretora):

| Linha | Valor |
| --- | --- |
| Comissão (vServ) | R$ 2.000,00 |
| ISS 5% | R$ 100,00 |
| Base do IBS/CBS (vBC = 2.000 − 100) | R$ 1.900,00 |
| IBS + CBS 8,85% sobre 1.900 | R$ 168,15 |
| Total da nota (sem retenções) | R$ 2.168,15 |

A divisão dos 8,85% entre CBS e IBS segue a regra de transição de 2027-28; o sistema da NFS-e calcula cada parte.

**Ponto para conferir com a consultoria:** a lei tira o ISS da base (§9) e também reduz a alíquota por causa do ISS (§10). As notas técnicas também tiram o ISS da base (vBC − vISSQN). Pela letra da lei, os dois descontos valem juntos, mas vale confirmar.

## 6. Prazos e rejeições

- **Produção:** NFS-e com o leiaute da reforma em produção desde 05/01/2026. No começo de 2026 o grupo IBS/CBS era opcional, mas quando é enviado o conteúdo já é validado (NT 004).
- **Obrigação em 2027:** não achei data oficial de quando o grupo passa a ser obrigatório. A NT 005 diz que as novidades sairão em data a divulgar no Portal da NFS-e.
- **Rejeição conhecida:** a NT 009 v1.01, item 2.10, rejeita a nota se o município do tomador ou do destinatário não bate com o cadastro do CNPJ ou CPF. Isso importa se o segurado for informado como destinatário.

## 7. O que não achei em fonte oficial

- Regra específica de NFS-e para corretagem de seguros ou serviços financeiros: nenhuma das notas lidas (NT 004, NT 005, NT 009) trata disso.
- O NBS 1.0906.11.00 e a ligação com o 010002 vieram de um buscador não oficial. Falta conferir no Anexo VIII da NFS-e.
- O código cIndOp (Anexo VII) não foi lido.
- O campo exato para identificar o segurado e garantir o crédito: deduzido do leiaute, não está escrito em norma.
- Data em que o grupo IBS/CBS vira obrigatório em 2027.
- Uma nota por apólice e tomador = seguradora vêm do guia da Fenacor, não de norma.

## 8. Fontes

- LC 214/2025, texto compilado (Planalto): arts. 182, 183, 189, 223, 228 e 233.
- Tabela de Classificações Tributárias (cClassTrib), Portal da Conformidade Tributária, versão V0074.
- NT 004 v2.00 NFS-e RTC (10/12/2025) e NT 005 v1.1 (19/11/2025), Portal da NFS-e.
- NT 009 v1.01 NFS-e (11/09/2026).
- Lista de serviços da LC 116 com códigos de 6 dígitos, Portal da NFS-e: 100102 para seguros.

## 9. Modelo fictício da nota (XML da DPS)

Nota de teste, com dados inventados, para a comissão de R$ 2.000 em janeiro de 2027. **\[NOVO RTC\]** marca o que a reforma criou e **\[CONFIRMAR\]** marca o que não achei em fonte oficial. O arquivo também está na pasta do projeto: modelo-dps-comissao-corretagem-2027.xml.

Conferido em 28/11/2026 no Portal da NFS-e (NT 004, 005, 007 e 009 v1.01, que é a mais nova) e na tabela de classificação tributária da SVRS. O portal da SVRS só traz notas técnicas da NF-e e NFC-e, não da NFS-e.

| Campo | Novo? | Valor no modelo |
| --- | --- | --- |
| indDest | Novo | 1 = destinatário não é o tomador |
| dest (CNPJ, nome, endereço, e-mail) | Novo | Segurado da apólice \[CONFIRMAR\] |
| IBSCBS (grupo) | Novo | Grupo inteiro da reforma |
| finNFSe | Novo | 0 = nota regular |
| indFinal | Novo | 0 = seguradora não é consumidor final |
| cIndOp | Novo | Código do Anexo VII \[CONFIRMAR\] |
| indDoacao | Novo | 0; a tabela da SVRS exige esse indicador no 010002 |
| CST | Novo | 010 |
| cClassTrib | Novo | 010002 |
| cTribNac | Já existia | 100102 |
| cNBS | Já existia | 109061100 \[CONFIRMAR\] |
| ISS (tribMun) | Já existia | 5%, não retido \[CONFIRMAR alíquota\] |

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--
  MODELO FICTÍCIO - NÃO TEM VALIDADE FISCAL. Dados de empresas, CNPJs e números inventados.
  DPS (pedido de NFS-e Nacional) de comissão de corretagem de seguros, competência jan/2027.
  Comissão R$ 2.000,00; ISS 5% suposto (depende do município); IBS+CBS 8,85% por fora.
  Base: NT 004 v2.00, NT 005 v1.1, NT 007 v1.0 e NT 009 v1.01 do Portal da NFS-e
  e tabela de cClassTrib da SVRS (consultada em 28/11/2026).
  Marcação: [NOVO RTC] = campo criado pela reforma. [CONFIRMAR] = valor não confirmado em fonte oficial.
-->
<DPS xmlns="http://www.sped.fazenda.gov.br/nfse" versao="1.01">
  <infDPS Id="DPS520870721111111100011100001000000000000123">
    <tpAmb>2</tpAmb>                       <!-- 2 = homologação (modelo de teste) -->
    <dhEmi>2027-01-15T10:00:00-03:00</dhEmi>
    <verAplic>ERP-SAGA-1.0</verAplic>
    <serie>00001</serie>
    <nDPS>123</nDPS>
    <dCompet>2027-01-15</dCompet>
    <tpEmit>1</tpEmit>                     <!-- 1 = prestador emite -->
    <cLocEmi>5208707</cLocEmi>             <!-- Goiânia (IBGE) -->

    <prest>                                <!-- Corretora (fictícia) -->
      <CNPJ>11111111000111</CNPJ>
      <IM>1234567</IM>
      <regTrib>
        <opSimpNac>1</opSimpNac>           <!-- 1 = não optante do Simples -->
        <regEspTrib>0</regEspTrib>
      </regTrib>
    </prest>

    <toma>                                 <!-- Seguradora que paga a comissão (fictícia) -->
      <CNPJ>22222222000122</CNPJ>
      <xNome>SEGURADORA EXEMPLO S.A.</xNome>
      <end>
        <endNac>
          <cMun>3550308</cMun>             <!-- deve bater com o cadastro do CNPJ (NT 009, item 2.10) -->
          <CEP>01000000</CEP>
        </endNac>
        <xLgr>AVENIDA EXEMPLO</xLgr>
        <nro>100</nro>
        <xBairro>CENTRO</xBairro>
      </end>
      <email>fiscal@seguradoraexemplo.com.br</email>
    </toma>

    <!-- [NOVO RTC] Destinatário diferente do tomador. Pela NT 009 (item 2.11) fica logo após o tomador.
         [CONFIRMAR] Usar o segurado aqui para garantir o crédito dele (art. 228, §2º, LC 214) é leitura nossa. -->
    <indDest>1</indDest>                   <!-- [NOVO RTC] 1 = destinatário não é o tomador -->
    <dest>                                 <!-- [NOVO RTC] Segurado da apólice (fictício) -->
      <CNPJ>33333333000133</CNPJ>
      <xNome>CLIENTE SEGURADO EXEMPLO LTDA</xNome>
      <end>
        <endNac>
          <cMun>5208707</cMun>             <!-- deve bater com o cadastro do CNPJ (NT 009, item 2.10) -->
          <CEP>74000000</CEP>
        </endNac>
        <xLgr>RUA EXEMPLO</xLgr>
        <nro>200</nro>
        <xBairro>SETOR EXEMPLO</xBairro>
      </end>
      <email>financeiro@clienteexemplo.com.br</email>
    </dest>

    <serv>
      <locPrest>
        <cLocPrestacao>5208707</cLocPrestacao>
      </locPrest>
      <cServ>
        <cTribNac>100102</cTribNac>        <!-- agenciamento, corretagem ou intermediação de seguros (lista oficial) -->
        <xDescServ>Comissao de corretagem - apolice 0001234 - segurado Cliente Segurado Exemplo Ltda</xDescServ>
        <cNBS>109061100</cNBS>             <!-- [CONFIRMAR] NBS 1.0906.11.00, visto só em fonte não oficial -->
      </cServ>
    </serv>

    <valores>
      <vServPrest>
        <vServ>2000.00</vServ>             <!-- comissão -->
      </vServPrest>
      <trib>
        <tribMun>                          <!-- ISS continua até 2032 -->
          <tribISSQN>1</tribISSQN>         <!-- 1 = operação tributável -->
          <tpRetISSQN>1</tpRetISSQN>       <!-- 1 = não retido -->
          <pAliq>5.00</pAliq>              <!-- [CONFIRMAR] alíquota do município da corretora -->
        </tribMun>
        <!-- tribFed: PIS/COFINS deixam de existir em 2027. Retenções de IR/CSLL seguem a regra atual.
             Pela NT 007, retenções de PIS/COFINS/CSLL somadas em vRetCSLL conforme tpRetPisCofins. -->
        <totTrib>
          <indTotTrib>0</indTotTrib>
        </totTrib>
      </trib>
    </valores>

    <IBSCBS>                               <!-- [NOVO RTC] Grupo inteiro da reforma -->
      <finNFSe>0</finNFSe>                 <!-- [NOVO RTC] 0 = nota regular -->
      <indFinal>0</indFinal>               <!-- [NOVO RTC] 0 = não é consumidor final (seguradora é empresa) -->
      <cIndOp>000000</cIndOp>              <!-- [NOVO RTC] [CONFIRMAR] código do Anexo VII (não lido) -->
      <indDoacao>0</indDoacao>             <!-- [NOVO RTC] 0 = não é doação; a tabela da SVRS exige o indicador para o 010002 -->
      <valores>
        <trib>
          <gIBSCBS>
            <CST>010</CST>                 <!-- [NOVO RTC] tributação com alíquotas uniformes -->
            <cClassTrib>010002</cClassTrib><!-- [NOVO RTC] operações do serviço financeiro (NFS-e e DERE) -->
          </gIBSCBS>
        </trib>
      </valores>
    </IBSCBS>
  </infDPS>
  <!-- Assinatura digital (Signature) entra aqui -->
</DPS>

<!--
  O QUE A NFS-e DEVOLVE CALCULADO (o emissor não envia), grupo NFSe/infNFSe/IBSCBS:
    vBC      = 2000,00 - 100,00 (ISS)           = 1900,00   [NOVO RTC]
    pIBSUF   = 0,05%   vIBSUF  = 0,95                       [NOVO RTC]
    pIBSMun  = 0,05%   vIBSMun = 0,95                       [NOVO RTC]
    vIBSTot  = 1,90                                         [NOVO RTC]
    pCBS     = 8,75%   vCBS    = 166,25   [CONFIRMAR: 10,85 - 2 (ISS) - 0,1 (IBS)]  [NOVO RTC]
    vTotNF   = vLiq 2000,00 + 166,25 + 1,90 = 2168,15      [NOVO RTC]
-->

```

**O que a NFS-e devolve calculado** (a empresa não envia; todos são novos):

| Campo | Valor |
| --- | --- |
| vBC (2.000 − ISS 100) | R$ 1.900,00 |
| IBS estadual 0,05% (vIBSUF) | R$ 0,95 |
| IBS municipal 0,05% (vIBSMun) | R$ 0,95 |
| CBS 8,75% (vCBS) \[CONFIRMAR\] | R$ 166,25 |
| Total da nota (vTotNF) | R$ 2.168,15 |

A tabela da SVRS confirma que, em 2027 e 2028, o IBS do setor financeiro é 0,1% (metade estadual, metade municipal). A CBS de 8,75% é conta minha: 10,85% menos 2 pontos do ISS menos 0,1% do IBS.

Ficaram fora do modelo, por não se aplicarem à corretora: indZFMALC (NT 007, Zona Franca), gDif, gReeRepRes, gDedRedIBSCBS e cCredPres. PIS e COFINS deixam de existir em 2027. As retenções federais de IR e CSLL seguem a regra atual e não foram simuladas.

**Ainda falta conferir:** os Anexos VI, VII e VIII oficiais (planilhas de 01/10 e 26/10/2026 no Portal da NFS-e). Eles trazem o leiaute completo, o código cIndOp e a ligação oficial entre serviço, NBS e cClassTrib, mas não consegui abrir as planilhas daqui.
