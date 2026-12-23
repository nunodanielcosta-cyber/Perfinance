<p align="center"><img src="thumb.png" width="600" alt="Finanças da família"></p>

# Finanças da família

App de gestão financeira familiar num único ficheiro (`index.html`), sem servidor e sem instalação.

**Abrir a app:** https://nunodanielcosta-cyber.github.io/Perfinance/

- **Web app (GitHub Pages):** funciona no telemóvel e no computador, também sem internet. Os dados ficam guardados no próprio dispositivo e não são enviados para nenhum servidor. Para usar os mesmos dados em vários telemóveis, ligue o **Google Drive** em *Dados e partilha*: a app guarda um ficheiro numa pasta do Drive partilhada com a família e junta as alterações de cada dispositivo (precisa de um ID do cliente OAuth e de uma chave de API do Google Cloud; os passos estão na própria app). Em alternativa, use *Descarregar cópia* e restaure-a no outro dispositivo.
- **Página no Claude (claude.ai):** os dados ficam na conta Claude, sincronizam entre dispositivos e podem ser partilhados com a família.

### Instalar no telemóvel

- **iPhone (Safari):** abra o endereço, toque em Partilhar › *Adicionar ao ecrã principal*.
- **Android (Chrome):** abra o endereço, menu ⋮ › *Instalar app* (ou *Adicionar ao ecrã principal*).

A app abre em ecrã inteiro, com o ícone próprio, como uma app normal. No Android, mantenha o dedo no ícone para *Nova despesa*. No iPhone, crie na app Atalhos a ação *Abrir URL* com `https://nunodanielcosta-cyber.github.io/Perfinance/#novo` (opcional: `?v=4,50&d=Café&c=Restaurantes`).

## Secções

| Secção | O que faz |
|---|---|
| **Início** | Avisos (pagamentos anuais a chegar, orçamento quase esgotado, fixos por lançar, objetivos com prazo). Saldo do mês, receitas, despesas, taxa de poupança, gastos por categoria, últimos 12 meses, património e fundo de emergência. |
| **Movimentos** | Despesas e receitas com categorias, pesquisa e filtros, agrupadas por dia. Fixos mensais lançados com um toque ou automaticamente no dia certo. Fotografia da fatura ou do talão em cada movimento. | Na versão Claude, a fotografia da fatura preenche o valor, a data, a loja e a categoria.
| **Orçamento** | Limite mensal por categoria, com aviso quando passa. Assinaturas e cobranças repetidas encontradas nos movimentos, com aviso de subida de preço. Evolução de cada categoria em 12 meses. Gestão das categorias. |
| **Projetos** | Etiqueta nos movimentos (viagem, obra, festa) com o total de cada projeto, as categorias e um orçamento opcional. |
| **Perguntar** | Na versão do Claude: perguntas em linguagem simples sobre os seus números, respondidas com os dados da app. |
| **Contas** | Conta à ordem, poupança, cartão de crédito e dinheiro, com saldos, transferências e acerto com o saldo do banco. |
| **Calendário** | Os pagamentos de cada dia do mês, reais e previstos, e os dias mais pesados. |
| **Garantias** | Quando acaba a garantia de cada compra, com aviso antes do fim. |
| **Investimentos** | ETF, PPR, Certificados de Aforro, depósitos, ações… Mostra o ganho ou a perda, a distribuição por tipo e o histórico de valores. |
| **Créditos** | Crédito à habitação, automóvel ou pessoal: fim do crédito, juros por pagar e simulação de amortização antecipada (reduzir o prazo ou a prestação, com comissão e comparação com investir). Plano para acabar com todos os créditos com um valor extra por mês: juro mais alto primeiro ou mais pequeno primeiro. |
| **Futuro** | Cenários "e se…": perder um salário, nascer um filho, mudar de casa ou amortizar o crédito, comparados com o futuro de hoje. Previsão mês a mês com base na tendência e sazonalidade dos seus meses (subsídios, férias, Natal). Projeção ano a ano a 5, 10 e 20 anos, com aumentos de rendimento, inflação, investimentos, fim dos créditos e acontecimentos previstos. Indica o ano da independência financeira. |
| **Objetivos** | Quanto juntar por mês para chegar a cada objetivo a tempo. |
| **Pagamentos anuais** | IUC, IMI, seguros, inspeção… Mostra quanto pôr de lado por mês e o mês mais pesado. |
| **IRS** | Simulação do imposto (salários, recibos verdes e rendas) com escalões de 2026 editáveis, IRS Jovem, dependentes e comparação entre declaração conjunta e separada: reembolso ou valor a pagar. Estimativa das deduções por tipo (gerais, saúde, educação, rendas, IVA de faturas), com limites editáveis. Com as faturas do e-fatura importadas, usa os setores e o IVA reais e lista as faturas pendentes. |
| **Filhos e mesadas** | Mesada, mealheiro, gastos e objetivo de cada filho. Modo filho: cada filho entra com o seu código e só vê a sua mesada, o mealheiro e o objetivo. |
| **Saúde financeira** | Nota de 0 a 100 (poupança, fundo de emergência, peso dos créditos, orçamento), com dicas e a evolução mês a mês. |
| **Património** | O que tem menos o que deve, mês a mês, com gráfico dos últimos 24 meses. |
| **Reforma** | Quanto terá na reforma, a pensão, o capital necessário, quanto poupar por mês e a dedução do PPR no IRS. |
| **Resumo do mês** | Nos primeiros dias do mês: quanto poupou, o que mais subiu, a nota de saúde e uma sugestão. |
| **Contratos** | Luz, gás, net, telemóvel, ginásio e seguros, com o fim da fidelização e aviso 2 meses antes para renegociar. |
| **Documentos e prazos** | Cartão de Cidadão, carta, passaporte, inspeção, vacinas: avisa antes de caducarem. |
| **Presentes e datas** | Aniversários, Natal e outras datas, com orçamento por pessoa, o que já foi gasto e o ano anterior. |
| **A sua inflação** | Compara o que a família gasta com o mesmo período do ano anterior, por categoria e nas mesmas compras. |
| **Registar por voz** | "Gastei 12 euros no café": botão Ditar no formulário e atalho da Siri (endereço #novo?q=…). |
| **Aparência** | Tema claro, escuro ou automático, cor de destaque, texto maior e esconder valores com um toque. |
| **Início à sua medida** | Escolher que cartões aparecem no Início e por que ordem. |
| **Pesquisar** | Um campo que procura em movimentos (texto ou valor), contratos, documentos, datas, objetivos, projetos, contas, investimentos e créditos. |
| **Gastos por pessoa** | Quanto gastou cada membro da família, por categoria, no mês, no ano ou nos últimos 12 meses. |
| **Cópias automáticas** | Uma cópia por dia neste dispositivo (últimas 7 diárias e algumas semanais) para repor dados, e lembrete para descarregar a cópia. |
| **Pagamentos do cartão** | Ao importar o extrato da conta, os pagamentos do cartão de crédito passam a transferência para o cartão (não contam como despesa); no extrato do cartão, o pagamento recebido é ignorado. |
| **Duplicações do cartão** | Deteta pagamentos do cartão já registados como despesa (por exemplo, de importações antigas), avisa e passa-os a transferência com um toque. |
| **Movimentos duplicados** | Em Dados e partilha, encontra movimentos repetidos (mesmo valor, mesma data ou dia seguinte, descrição igual ou parecida), mantém o mais completo e apaga as cópias escolhidas, com Anular. |
| **Carros e Cabeleireiro** | Novas categorias Carros (oficina, pneus, inspeção, IUC) e Cabeleireiro e beleza, com reconhecimento automático, e ícones redesenhados e centrados. |
| **Jogos e consolas** | Categoria para a coleção de videojogos e consolas (GameStop, CeX, Steam, eShop, PlayStation Store…), reconhecida automaticamente. |
| **Design no iPhone** | Topo mais limpo, cartões e destaque mais compactos, filtros em linhas próprias, orçamento com nomes legíveis, valores com separador de milhares e o € junto ao valor. |
| **Obra por especialidade** | Compras da obra classificadas por fase e especialidade (grosso, eletricidade, canalização, acabamentos…), com sugestão automática, orçamento por especialidade e custo por m². |
| **Coleção** | Jogos, consolas e acessórios com preço pago, valor atual, plataforma, estado e fotografia; o total entra no património. |
| **Ano em revista** | Destaques do ano: mês mais caro e mais leve, maior despesa, loja mais frequente, o que subiu, dias sem gastar, subscrições e investimento nas obras. |
| **Saldo explicado** | No Início, "Poupado e investido" e, quando o saldo fica negativo por investir, uma nota a dizer quanto veio de poupanças anteriores e para onde foi. |
| **Movimentos por conta** | Em Movimentos, botões para ver todas as contas ou só uma conta ou cartão, com o saldo atual, entradas e saídas dessa conta (transferências incluídas). Em Contas, tocar numa conta abre os movimentos dela. |
| **Compras pelo Revolut a dobrar** | Deteta débitos "Revolut" no Santander ou no cartão com o mesmo valor de uma compra (ou carregamento) no Revolut, até 3 dias de diferença, e passa-os a transferência; opção para corrigir sozinho ao importar. | Cada par tem uma caixa para desmarcar os que não são a mesma compra (ficam ignorados); levantamentos em numerário não entram.
| **Drive sem janela de escolha** | "Usar ficheiro partilhado" procura primeiro no Google Drive os ficheiros criados pela app e liga com um toque, sem a janela da Google (que no iPad pode falhar por causa dos cookies). |
| **Contas na importação** | Ao importar, escolhe-se a conta do extrato ou cria-se uma nova (sugerida pelo banco reconhecido), com saldo de hoje opcional; movimentos repetidos são ignorados e as transferências entre as suas contas juntam-se numa só. |
| **Aprender categorias** | Propõe categorias para os movimentos em "Outros" com base nos que já categorizou (mesma descrição ou mesma loja), aplica-as na importação e, ao corrigir um movimento, oferece mudar todos os iguais. |
| **Google Drive no iPhone/iPad** | Entrada pela página da Google (sem janela à parte), janela de escolha ajustada ao ecrã com botão para fechar, e alternativas: criar o ficheiro no Meu Drive ou ligar por link. |
| **Movimentos duplicados** | Em Dados e partilha, encontra movimentos repetidos (mesmo valor, mesma data ou dia seguinte, descrição parecida), mantém o mais completo e apaga as cópias escolhidas, com Anular. Repor uma cópia de segurança passa a substituir os dados também no Google Drive, e a sincronização deixa de duplicar movimentos iguais registados em dois dispositivos. |
| **Bens** | Casas, terrenos, garagens, lojas, carros, ouro, arte e participações em empresas, com valor estimado, crédito associado e rendas; quadro "Tudo o que tem" com o património total. |
| **Imóveis em construção** | Preço total, tranches pagas e por pagar com datas previstas, progresso, avisos e lembretes no calendário; aparece em Investimentos e no Património. |
| **Movimentos ligados a um bem** | Cada despesa (registada ou importada) pode ser marcada como investimento num imóvel ou bem; soma no custo da obra, não conta como despesa do mês, e a importação aprende para os extratos seguintes. |
| **Novas categorias** | Subscrições (Apple, Netflix, Spotify, PlayStation Plus…) e Casa e decoração (IKEA, Leroy Merlin…), reconhecidas na importação e acrescentadas às listas que já existem. |
| **Bens no Futuro** | A projeção ano a ano soma os imóveis e bens ao património; as tranches da obra saem da liquidez no ano previsto e passam para o valor da casa; valorização dos imóveis opcional. |
| **Relatório anual** | Resumo do ano: receitas, despesas, poupança, para onde foi o dinheiro, comparação com o ano anterior e tabela mês a mês. Guarda-se em PDF. |
| **Dados e partilha** | Configuração inicial guiada, lembretes para o calendário do telemóvel (.ics), partilhar com a família, importar o extrato do banco (CSV ou Excel: Santander, CGD, Millennium, Novo Banco, ActivoBank, Revolut, Moey) e a lista de faturas do e-fatura, cópia de segurança e restauro, exportação para Excel. Regras de categorias aprendidas com as suas correções. Bloqueio da app com código e Face ID / impressão digital. |

As projeções e as estimativas de IRS são simplificadas e não são aconselhamento financeiro.
