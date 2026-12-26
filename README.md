# Folha de pessoal da UFPB — 2026

Painel interativo (HTML único, sem dependências externas) elaborado pela CODEOR/PROPLAN para decisão superior.

## `index.html` — SIGEPE × SIAFI e o que falta para dezembro

Painel refeito em 04/12/2026, com três abas, sempre com UFPB e HULW em separado:

1. **Dezembro: o que falta e onde detalhar** — por unidade e PTRES: folha de dezembro, saldo de empenho a liquidar, crédito disponível já detalhado, crédito a liberar (sem PI) e falta de crédito; por natureza (elemento), quanto reforçar de empenho e quanto detalhar; por subitem e nota de empenho, quanto reforçar ou anular.
2. **SIGEPE × SIAFI** — folha do SIGEPE (DW SIAPE, por conta contábil) contra o liquidado no SIAFI nas mesmas naturezas de despesa, mês a mês e por natureza; conferência do 13º de novembro.
3. **Método e fontes**.

Atualização de 24/12/2026: a aba 1 passa a usar a **folha de dezembro já processada no SIGEPE** (DW SIAPE extraído em 24/12/2026, de janeiro a dezembro), com a patronal do RPPS estimada pelo PSS descontado dos ativos; as projeções anteriores (modelo sobre o SIAFI e planilha da PROGEP) continuam selecionáveis. Empenho pelo Tesouro Gerencial de 23/12/2026 (folha de dezembro ainda não apropriada). O crédito disponível foi conferido na tela do SIAFI (CONRAZAO 622110000) em 24/12/2026 às 10h19, e o painel mostra o crédito que chegou depois do relatório. Novo quadro compara o pedido de crédito da PRA (Ofício Eletrônico nº 12/2026 – DAF/CCF/PRA, processo 23074.135460/2026-17) com a folha, o empenho e o crédito detalhado, linha a linha. Às 11h33 foi registrada a nota de crédito 2026NC002705 (R$ 9.361.110,11, seis sequenciais), que detalhou todo o crédito recebido no dia nas ações 20TP e 09HB (UFPB e HULW, este depois de descentralizado da UG 153071 para a 153065) e remanejou crédito de aposentadorias para pensões e sentenças na 0181; o painel já aplica a nota sobre o crédito lido na tela. Às 11h54 foi registrada a 2026NC002706 (R$ 117.256,01, quatro sequenciais), que remanejou crédito detalhado sem empenho nos benefícios da UFPB (PTRES 214936, 214937 e 249710); ficam pendentes só os remanejamentos que dependem de anulação de empenho. Às 12h07 entrou a dotação por plano orçamentário e IDUSO da 212B, lida no SIOP: novo quadro propõe o remanejamento entre POs de mesmo IDUSO (R$ 101.645, do auxílio-transporte para pré-escolar e alimentação) e mostra o que fica de fora (funeral e natalidade de inativos, IDUSO 0). Às 12h22 foi registrada a 2026NC002707 (R$ 101.645,00 devolvidos de 33.90.49 a 33.90.00 no PTRES 214936) e enviado o pedido 743208 no SIOP; o painel mostra o crédito reservado ao pedido, fora do saldo do PO de origem.

Atualização de 26/12/2026: empenho e crédito pelo **Tesouro Gerencial de 24/12/2026**, que já traz o crédito recebido e as notas de crédito de 24/12 (2026NC002705, 2706 e 2707); a leitura da tela do SIAFI deixa de ser aplicada. A **folha de dezembro do HULW foi apropriada em parte** (R$ 16.707.151,71 liquidados desde 23/12): para o HULW a aba 1 mostra só o que ainda falta liquidar, e um quadro novo compara, por subitem, a folha de dezembro com o que o SIAFI já liquidou. A da UFPB ainda não foi apropriada. O quadro do pedido da PRA passa a mostrar o que foi empenhado depois do pedido (R$ 25.901.560,36) e traz as notas de empenho da GECC. A GECC do concurso do DME (R$ 3.116,81) usa recurso próprio, com crédito detalhado pela 2026NC002710, de 26/12, e empenho a emitir. O crédito devolvido pela 2026NC002707 aparece como indisponível no SIAFI, reservado ao pedido 743208 do SIOP.

## `completo.html` — painel anterior

O painel anterior, com 15 abas (visão executiva, composição, descontos, execução, conciliação, pagamentos por documento, histórico, projeções, PTRES, folha × notas de empenho, modelo SPO com exportação em Excel, PROGEP × SIAFI), fica preservado na posição de 03/12/2026.

Fontes: SIAPE/SIGEPE (DW SIAPE), SIAFI / Tesouro Gerencial, planilha de projeção da PROGEP. Valores em R$ exatos (com alternância para R$ milhões).
