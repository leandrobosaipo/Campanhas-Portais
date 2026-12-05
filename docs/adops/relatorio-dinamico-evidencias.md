# AdOps · Guia do relatório de evidências

O [relatório de evidências](https://sites.codigo5.com.br/reports/adops-evidencias/) reúne as capturas por campanha, portal, posição e data. O acesso exige uma conta Google autorizada. Essa exigência vale também para os dados, as imagens, os PDFs e os arquivos ZIP.

## Como consultar

1. Abra o endereço permanente e entre com a conta autorizada. Se o acesso for recusado, confira a conta selecionada e procure a pessoa responsável pelas permissões.
2. Escolha o mês, o portal e o período. Busque a campanha pelo nome ou pelo número da PI, o Pedido de Inserção. O mês atual segue o horário de Cuiabá.
3. Confira a vigência e a posição contratada. Abra a imagem do dia para comparar o anúncio, o domínio, a data e a hora. Use os detalhes para identificar a origem da evidência.
4. Para baixar o pacote, selecione uma PI e um portal, confira as datas e escolha a exportação. Acompanhe a geração até o fim. Se a conexão cair, retome a consulta ao trabalho existente antes de pedir outro.

O horário de atualização indica quando os dados do relatório foram gerados. A hora de cada captura está nos detalhes da própria evidência. Um link compartilhado não concede permissão de leitura.

### Recursos da interface

O cabeçalho apresenta o período, a atualização e os totais. Os filtros de publicação e evidências ajudam a separar o que está no ar do que ainda precisa de conferência. Abra os painéis de rotina, fontes e agenda para consultar o andamento. Na visualização de uma evidência, navegue entre datas e confira a imagem inteira, inclusive o rodapé. A barra de progresso deve informar a etapa por texto e indicar sucesso ou falha sem depender apenas da cor.

## Quando conferir

Todos os horários seguem o fuso de Cuiabá. A aplicação mantém as regras e os registros. O n8n agenda as verificações e acompanha o resultado.

| Quando | O que acontece | Como interpretar |
|---|---|---|
| A cada cinco minutos | Verificação da planilha e do Drive | Confira a última leitura bem-sucedida de cada fonte. |
| Às 08h | Revisão das pendências do dia anterior | Consulte a origem da falha antes de recuperar uma imagem. |
| Das 18h às 21h30, a cada meia hora | Conferência das capturas do dia | O primeiro ciclo solicita o que falta. Se tudo estiver aprovado, os próximos podem terminar sem gerar arquivos. |
| Às 22h15 | Atualização diária do relatório mensal | Compare o horário de geração, as datas e os arquivos. Aprovações também podem atualizar o relatório antes desse horário. |
| Às 22h20 | Conferência de fechamento | Consulte o resultado da atualização e as pendências que permaneceram abertas. |

### Se uma imagem não aparecer

- **Antes das 18h ou com o lote em andamento**, aguarde a conclusão da rotina. O dia em curso ainda está na janela de captura.
- **Se a auditoria já aprovou a imagem**, confira os filtros, o mês e o horário da última atualização. Uma diferença temporária pode ocorrer enquanto o relatório é gerado.
- **Se a captura falhou**, confira a fonte, a peça, a posição e o recibo da tentativa. Verifique se há recuperação programada. Preserve os arquivos aprovados e evite solicitações simultâneas.
- **Se houver erro de acesso**, entre novamente pelo endereço permanente. Não torne um arquivo público para contornar o login.

## Regras de decisão

- Confira a PI original ou o e-mail de contratação, depois a planilha, o AdOps e o AdRotate. Em caso de divergência, registre o que precisa ser resolvido antes de alterar a campanha.
- A peça é obrigatória. O link de destino é opcional. Sem endereço informado ou já cadastrado, o banner pode funcionar sem clique. Preserve um destino válido existente. Se o endereço informado for inválido ou houver destinos conflitantes, solicite correção ou escolha.
- Em uma renovação confirmada, confira o anúncio existente, a mídia, a posição e a agenda antes de criar qualquer registro. Preserve o histórico da vigência anterior.
- Consultar ou auditar o relatório não autoriza publicar campanhas, excluir dados ou enviar mensagens. Uma autorização específica só vale para a ação apresentada. Não repita envios de entrega incerta.

## Critérios de validação

**Captura diária.** Compare as inserções previstas para a data com as efetivamente auditadas. Verifique uma evidência válida por inserção e dia, a finalização do trabalho, o acesso autorizado ao arquivo e a correspondência com a imagem do relatório. Um disparo bem-sucedido do agendador, sozinho, não confirma a captura.

**Retroativos.** Preserve os originais. Confira candidatos isolados e promova apenas o arquivo aprovado. Registre a data representada, o instante real e a origem na auditoria técnica. Identifique a reconstrução na entrega conforme o [contrato de apresentação](../../ops/fastapi-docs/apresentacao-retroativos.md). Uma reconstrução, por si só, não comprova a exibição histórica. O aceite documental é uma decisão separada.

**Exportação.** Use a exportação assíncrona oficial por PI e portal. Na variante web, confira uma imagem JPEG progressiva por página do PDF de prints, a folha de contato, a auditoria e as somas de integridade. Preserve os PNGs originais. A declaração final depende do encerramento da vigência e da conferência das evidências.

**Privacidade.** Verifique o funcionamento com autorização e o bloqueio sem sessão, inclusive para links diretos. Mantenha cadastros, recibos individuais, credenciais e instruções internas de infraestrutura fora da documentação pública.
