# CRAS Desktop

Este repositório público é usado para distribuir atualizações do CRAS Desktop
por meio de GitHub Releases. O aplicativo instalado verifica a versão ao
iniciar e avisa quando há uma atualização. A instalação aguarda operações em
andamento, substitui somente o executável e reabre o sistema automaticamente.
Se o aviso não for respondido em 3 minutos, a atualização começa sozinha; também
é possível adiá-la por 10 minutos.

## Perfis familiares e filas

- Iniciar atendimento técnico pela fila abre um espaço próprio com os dados da
  pessoa, o perfil familiar e seus integrantes. A técnica pode transferir a
  pessoa para outro perfil ou incluir integrantes.
- Cada atendimento cria ou localiza automaticamente o perfil familiar da
  pessoa. O ID numérico é exibido na fila e reutiliza o menor número livre
  quando um perfil deixa de existir.
- A Recepção pode incluir uma observação opcional, visível apenas para quem
  está designado para receber aquele atendimento.
- O acompanhamento ocorre pelas filas de Cadastro Único e Atendimento
  Técnico; a tela de anotações foi removida.

## Sincronização e perfis

Os registros são sincronizados automaticamente após cada gravação com o
servidor central, sem pedir para escolher entre a cópia local e a do servidor.
Alterações em campos diferentes são combinadas; se o mesmo campo divergir,
prevalece Admin, seguido da Recepção/Estagiário em atendimentos e PAA, do
Técnico no Atendimento Técnico ou da Cadastradora na fila do Cadastro Único.
Para evitar perda de campos que uma versão antiga desconhece, todos os
dispositivos precisam estar na mesma versão; clientes sem versão compatível
são recusados com uma mensagem para atualizar.
Se a sincronização automática não localizar o servidor central ou faltar a
credencial de sincronização do usuário, o aplicativo agora informa o motivo no
status de sincronização e em **Configurações → Servidor central**. Confirme
também que os computadores estão na mesma rede local e que o servidor central
está ativo.

Somente administradores usam senha para entrar; a senha de administrador deve
ter no mínimo 4 caracteres. Os demais usuários entram selecionando seu nome e
sua função, sem senha local. As credenciais criptográficas necessárias para
sincronização e chat continuam sendo preservadas e usadas nos bastidores; a
autenticação do servidor central não foi alterada. Novos usuários recebem uma
credencial de sincronização aleatória, sem senha conhecida ou solicitada.
Na tela de entrada, marque **Lembrar este usuário e pular o login neste
dispositivo** para abrir automaticamente essa conta nos próximos inícios. Isso
também se aplica ao Admin; use somente em um dispositivo de acesso controlado.
Desmarque a opção ou troque de usuário para encerrar esse acesso automático.
No Atendimento Técnico, somente a pessoa designada recebe o aviso de ociosidade.
Todas as cadastradoras recebem o aviso do Cadastro Único; a Recepção e o
Estagiário não recebem esses avisos. Um Admin pode ser habilitado na Gestão de
usuários para também ser designado como Técnico, mantendo suas permissões
administrativas. A Recepção e o Estagiário podem encerrar diretamente qualquer
fila, inclusive enquanto ainda aguarda; essa ação tem prioridade na sincronização
com o servidor central. Quando a Recepção finaliza uma fila atribuída,
a pessoa designada recebe a pergunta de confirmação; sem responsável designado,
a pergunta não é exibida.

O perfil Estagiário tem as mesmas ações operacionais da Recepção no computador.
No celular, o sistema completo continua disponível, mas a tela inicial destaca
a fila do Atendimento Técnico. O Estagiário pode adquirir uma pasta sem iniciar
o atendimento; a fila mostra quem a retirou e quando. Ele pode devolver a
própria pasta à fila.

### Perfis familiares e senhas

Cada perfil familiar recebe automaticamente um ID numérico. Novas pessoas
recebem o menor ID ainda livre; quando alguém é transferido para outro perfil,
o ID do perfil que ficou vazio pode ser reutilizado no próximo cadastro. A
fila mostra esse ID junto à pasta. O perfil reúne os integrantes e seu
responsável. Durante um atendimento técnico iniciado, a técnica pode usar
**Adicionar ao perfil familiar** na fila.
Na inicialização e na sincronização central, perfis com o mesmo CPF são
unificados no menor ID existente; todos os atendimentos e vínculos de
sincronização são redirecionados para esse perfil, preservando o histórico.
Nomes iguais com CPFs diferentes permanecem separados.

A gestão de perfis permite adicionar, transferir e remover integrantes. Ao
remover alguém, a equipe escolhe entre criar um novo perfil, transferir para
outro perfil ou preservar a pessoa como fantasma, mantendo o histórico. O
registro de óbito tem opção **Cancelar**; as mudanças de perfil podem ser
desfeitas imediatamente.

Em **Configurações**, Admin pode definir o prazo de inatividade entre 3 e 5
anos (padrão: 5). A aba de pendências e os lembretes semanais são destinados à
Recepção e ao Estagiário. **Manter assim** conserva o perfil pendente;
**Excluir os dados** remove o perfil ativo e mantém os registros históricos
como fantasmas. Perfis e prazo são sincronizados e incluídos nos backups; as
telas são responsivas para celulares e tablets.

Somente **adm.dev** pode alterar senhas de administradores pela Gestão de
usuários. A troca exige a senha atual do administrador, validação no servidor
central e uma nova senha de 4 a 128 caracteres.

O chat também está disponível no celular em tela cheia, com avisos gerais,
conversas individuais, histórico paginado, emojis, imagens/GIFs e vínculo de
pessoa à recomendação. As mensagens são consultadas e enviadas pelo servidor
central usando a conexão móvel HTTPS.
Após a primeira validação, o código móvel não é salvo: uma chave criptográfica
não exportável é guardada no armazenamento local do navegador para reconhecer
aquele celular nas próximas aberturas. Bloqueie o aparelho e não compartilhe o
perfil do navegador. Limpar os dados do navegador ou trocar/desativar o código
exigirá uma nova validação; o login individual do usuário continua separado.

### Pessoas e atendimentos manuais

Atendimentos antigos sem perfil recebem um perfil automaticamente quando o
usuário entra no sistema. Atendimentos novos localizam o perfil pelo CPF ou
criam outro quando a pessoa ainda não estiver cadastrada. Registros históricos
sem nome também recebem um perfil e ID próprios; o perfil os identifica como
**Atendimento sem identificação**, sem inventar dados pessoais.

Endereço e número são informados em um único campo: a primeira vírgula separa o
endereço do número; o restante pode incluir complemento, por exemplo
`Rua A, 12, fundos`. O campo continua opcional. Nacionalidade é obrigatória no
atendimento; **Brasileiro** aparece primeiro, e Enter seleciona a primeira
opção visível na pesquisa.

Somente Cadastradoras podem registrar manualmente atendimentos concluídos.
Esses registros são gravados primeiro no dispositivo da profissional e
sincronizados com o servidor quando houver conexão; não entram nas filas do dia.
As anotações de versões anteriores não são mais exibidas nem editáveis. Dados
antigos ainda presentes em backups ou no servidor são mantidos apenas para
compatibilidade e não fazem parte do fluxo atual de atendimento.

## Servidor central e operação offline

Execute o CRAS Desktop no notebook que será o servidor central, entre como
Admin e ative **Este computador é o servidor central** em
**Configurações → Sincronização**. Mantenha-o ligado e aberto. O SQLite desse
computador guarda o estado central; os outros desktops o localizam
automaticamente por mDNS na rede local, sem configurar endereço IP ou código
compartilhado. Se mDNS não estiver disponível, o aplicativo também tenta
localizar o servidor na rede local. Mantenha somente um computador ativado
como servidor central.
Não exponha as portas 8765 e 8766 à Internet. Uma rede cabeada Ethernet
funciona sem Wi‑Fi.

Os postos mantêm uma cópia local para que a Recepção continue registrando e
operando filas quando não houver nenhuma rede. As gravações locais são enviadas
ao servidor quando a conexão retorna; os conflitos são mesclados pelas regras
de prioridade por perfil já existentes. Os outros postos podem aguardar o
servidor. Para localizar o servidor, os dispositivos devem estar na mesma rede
local; políticas de rede podem bloquear mDNS e a descoberta automática.

No computador configurado como servidor central, o sistema também atualiza
automaticamente `%LOCALAPPDATA%\CRAS-Desktop\exports\cras-machine-data-v1.json`
após cada gravação ou sincronização. O JSON tem `format`, `version`,
`exportedAt`, `revision`, `appointments` e `paaRecords`; não inclui preferências,
credenciais nem metadados internos de conflito. Também inclui a coleção
`people` com os IDs numéricos, sem a chave interna de associação. A gravação é substituída de
forma atômica para que um leitor não encontre um arquivo pela metade. O arquivo
contém dados pessoais e deve ser acessado somente por programas autorizados
neste computador; não compartilhe a pasta na rede sem controles de acesso.
O Admin pode conferir o caminho e o estado da exportação em Configurações.

### Primeira migração do computador Principal

Atualize o CRAS Desktop em todos os computadores e ative o servidor central no
notebook. No computador Principal atual, aguarde a descoberta automática e a
conclusão da sincronização antes de abrir os demais postos. Essa primeira
sincronização mescla o conteúdo do Principal ao SQLite do servidor; ela não
apaga os dados locais. Cada usuário deve entrar e criar ou validar sua senha
individual em cada posto. Ative o backup diário no notebook servidor e confira
os arquivos em
`%LOCALAPPDATA%\CRAS-Desktop\backups`.

### Trocar ou recuperar o servidor central

Com o servidor antigo funcionando, entre como Admin e use **Configurações →
Resumo operacional → Exportar pacote para trocar o servidor**. Copie o arquivo
`.sqlite3` para uma mídia externa protegida. Esse pacote contém o banco completo,
incluindo dados pessoais, credenciais e conversas, e não é criptografado pelo
aplicativo. Antes de exportar, sincronize todos os outros postos para incluir
suas alterações. Em uma troca planejada, desative o servidor antigo depois de
exportar o pacote.

No computador substituto, instale e abra o CRAS Desktop, entre como Admin e use
**Restaurar pacote neste computador** antes de ativar outro servidor. A
restauração substitui o armazenamento local desse computador e ativa o servidor
central após validar o pacote; o aplicativo reinicia para carregar os dados.
Não restaure por cima de dados locais que ainda não foram sincronizados. Se o
servidor antigo falhar, somente será possível recuperar os dados incluídos na
cópia exportada mais recente; mantenha cópias em mídia externa atualizadas.

### Celulares Android e iOS

Um Admin configura um código móvel de pelo menos 12 caracteres em
**Usuários → Acesso pelo celular**. Na primeira conexão, acesse um dos endereços
HTTPS exibidos quando o servidor central está ativo. Os QR codes usam o endereço
IPv4 local atual do servidor para evitar falhas de resolução do nome `.local`
em alguns celulares; se a rede do computador mudar, leia o QR atualizado.
Primeiro, escaneie o QR do certificado CA, confira a impressão digital e
instale-o como confiável. Depois, escaneie o QR do CRAS para abrir diretamente
o aplicativo HTTPS. No
iPhone, faça os dois passos no Safari; após instalar o perfil em Ajustes, ative
a confiança total em Ajustes → Geral → Sobre → Ajustes de Confiança do
Certificado. Permita o acesso à rede local se o iOS solicitar. Para instalar o
atalho, use Compartilhar → **Adicionar à Tela de Início**. Após carregar e
autenticar uma vez, a aplicação e os dados ficam disponíveis offline naquele
dispositivo; alterações feitas offline são sincronizadas quando o servidor
volta.

Celulares precisam de Wi‑Fi ou outra conexão para a primeira instalação e para
sincronizar; sem qualquer rede, só podem usar a cópia offline previamente
carregada. Não use Wi‑Fi público nem exponha as portas 8765 e 8766 à Internet.
Se aparecer “servidor indisponível” antes de enviar o código, ele ainda não foi
validado: confirme que o CRAS Desktop está aberto, conecte os dispositivos à
mesma rede privada, leia o QR atualizado e permita o CRAS Desktop nas regras de
rede privada do Firewall do Windows. Instalar a CA valida o certificado, mas
não libera a conexão no firewall.

## Chat e backups

O botão **Chat** abre a equipe. Na lista lateral, escolha **Avisos gerais** para
enviar a todos ou selecione uma pessoa para abrir a conversa individual. O
histórico e os anexos individuais ficam visíveis somente aos dois participantes.
Enter envia a mensagem; Shift+Enter cria uma nova linha. Mensagens, emojis e
imagens/GIFs (PNG, JPG, GIF ou WebP, até 2 MB) são enviados ao servidor central. Uma
recomendação pode ser vinculada a um atendimento existente; o chat mostra o
nome e somente os dois últimos dígitos do CPF para ajudar a identificar a
pessoa. A referência não altera a fila. Se o servidor estiver indisponível, a
mensagem fica na fila local de reenvio. Antes da limpeza mensal, cada PC arquiva
as mensagens antigas em
`%LOCALAPPDATA%\CRAS-Desktop\chat-backups`. Esses arquivos compactados
permanecem no próprio computador até serem removidos manualmente.

No computador principal, um Admin deve ativar **Este é o PC Principal (backup
diário)** nas Configurações. O CRAS cria backups compactados diários do
histórico, encaminhamentos, usuários e dados do PAA em
`%LOCALAPPDATA%\CRAS-Desktop\backups`, mantendo os 30 mais recentes. O arquivo
`.json.gz` pode ser selecionado diretamente em **Exportação → Importar backup**;
antes de confirmar, o aplicativo apresenta a quantidade de atendimentos, itens
do PAA, encaminhamentos e usuários que serão mesclados aos registros locais.
Os backups JSON e automáticos também preservam pessoas e IDs numéricos. As
contas incluem hashes de senha com salt; proteja os backups adequadamente.

O histórico continua completo e independente do preenchimento automático do
formulário. Cada encaminhamento é exibido em uma linha própria; **Excluir
encaminhamento** remove somente aquela fila, enquanto **Excluir atendimento**
remove o registro inteiro. A tabela mostra 50 registros por página; filtros e
exportação continuam consultando o histórico inteiro.

No CRAS Desktop, o envio dos registros do PAA ao Google Sheets é configurado
separadamente: em **Configurações → Sincronização**, informe o URL publicado do
Apps Script e o token de acesso, e conecte. O URL fica salvo nas configurações;
o token é validado e mantido apenas enquanto o aplicativo estiver aberto. Depois,
use **Enviar pendentes ao Google** na aba PAA. Novos registros e alterações
também são enviados automaticamente enquanto houver conexão ativa.
O mês de participação é escolhido manualmente entre os quatro meses seguintes;
o sistema não avança a seleção automaticamente.

## Relatórios

No histórico, clique no cabeçalho de uma coluna para pesquisar nela e ordenar
os resultados. Filtros de colunas diferentes são combinados e a última coluna
escolhida recebe prioridade na ordenação.

Monte uma tabela personalizada informando o período e, opcionalmente, atendente,
tipo de encaminhamento, nome e ID do perfil. Desmarque uma coluna na prévia para
retirá-la da tabela e da exportação `.ods`, compatível com LibreOffice Calc e
Excel, ou `.csv` para intercâmbio. Nas exportações por dia, mês ou histórico
completo, escolha entre Excel formatado (`.xls`) e CSV (`.csv`); ambas incluem
o ID do perfil.

## Recursos de qualidade de vida

O indicador no topo informa se os dados estão locais, sincronizando, pendentes
ou offline. Em **Configurações**, desative **Mostrar mensagens de
sincronização** para ocultar os avisos temporários; isso não interrompe a
sincronização nem remove o indicador.

Um atendimento ainda não registrado é salvo como rascunho local, separado por
usuário e dispositivo. Ao entrar novamente com o mesmo usuário, escolha
**Restaurar rascunho** ou **Descartar**. O rascunho não é enviado ao servidor.
No histórico, filtros recorrentes podem ser salvos neste dispositivo (até 20).
Use **Alt+Shift+F** para pesquisar no histórico, **Alt+Shift+N** para iniciar
um atendimento e **Alt+Shift+Q** para abrir as filas quando disponíveis. A
pesquisa rápida também localiza por nome, CPF, telefone, endereço, técnico ou
encaminhamento. Os botões de ação rápida no painel de atendimentos oferecem
acesso às filas e ao formulário.

O ícone de folha com lápis abre a personalização do painel. Escolha quais ações,
indicadores e filas aparecem; arraste cada item pela alça para mudar sua ordem
ou use os controles **Subir** e **Descer**. A configuração é salva localmente
por usuário e dispositivo, sem sincronização com o servidor; **Restaurar padrão**
reaplica todos os itens. A disponibilidade de cada fila ainda respeita as
permissões do perfil. O tutorial, aberto pelo botão de ajuda, explica as tarefas
de cada função, a personalização, a solução de falhas comuns e as atualizações.

As filas destacam o tempo aguardado ou em atendimento, priorizam os registros
mais antigos e mostram quando o tempo de aviso foi ultrapassado. O resumo do
dia separa itens concluídos, em atendimento e aguardando. Em **Configurações**,
o Admin também pode conferir a data da última cópia automática; uma cópia com
mais de 36 horas é sinalizada para verificação, além de ver o último horário de
sincronização e a contagem local de atendimentos e registros do PAA. O botão
**Sincronizar agora** tenta novamente sem aguardar o ciclo automático. Quando
um app volta ao primeiro plano ou detecta a virada do dia, ele atualiza filas e
solicita uma sincronização imediata com o servidor central.

## Atualizações

O atualizador verifica o GitHub ao abrir o executável e valida os downloads
com SHA-256. Ao detectar uma nova versão, oferece **Atualizar** ou **Atualizar
daqui a 10 minutos**; sem resposta por 3 minutos, inicia automaticamente. A
instalação espera o término das operações em andamento, substitui somente o
executável e reabre o sistema. Antes de substituir o arquivo atual, a nova
versão testa o runtime Python em uma pasta temporária própria do aplicativo;
se esse teste falhar, o aplicativo atual continua aberto. Depois da troca, a
nova versão também precisa responder no servidor local para a atualização ser
considerada concluída. Se essa inicialização falhar, a versão anterior é
restaurada e reaberta. A conexão HTTPS usa o repositório de certificados
confiáveis do Windows para respeitar certificados corporativos instalados no
sistema. Consulte `%LOCALAPPDATA%\CRAS-Desktop\update.log` para ver o
diagnóstico.

O ícone do executável Windows usa `app-icon.ico`, com os mesmos desenhos e
cores de `app-icon.svg`; atualize os dois arquivos quando a identidade visual
mudar.
