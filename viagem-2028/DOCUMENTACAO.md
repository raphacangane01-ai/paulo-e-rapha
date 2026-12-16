# Documentação Técnica e Manual do Usuário

Sistema: Viagem em Família 2028 (app de planejamento da viagem ao Uruguai e a Buenos Aires)
Versão atual: 2.4
Desenvolvido por: Raphaella Cangane
Diretório: viagem-familia-2028/ (publicado em https://raphacangane01-ai.github.io/paulo-e-rapha/viagem-2028/, pasta viagem-2028 do repositório paulo-e-rapha)

```
viagem-familia-2028/
  site/index.html                         app completo (vai para o GitHub Pages)
  supabase/schema.sql                     tabelas, segurança e as 23 recomendações iniciais
  supabase/functions/app/index.ts         função usada pelo app (código da família)
  supabase/functions/*/comum.ts           trecho comum às duas funções
  supabase/functions/recomendacoes/index.ts  função que recebe a Muse (token)
  fonte/                                  arquivos de origem usados pelo build.py
  build.py                                monta os arquivos finais a partir de fonte/
  DOCUMENTACAO.md                         este documento
```

## 1. Visão Geral

O app organiza a viagem da família (06 a 27/03/2028, 22 dias, rota pela fronteira: carro até Foz do Iguaçu, voos por Puerto Iguazú, Uruguai, Buenos Aires e Paraguai na volta) num só lugar, com dados compartilhados entre os aparelhos da Raphaella e do Paulo e recomendações de lugares enviadas toda semana pela Muse (IA da Meta).

Etapas principais:

1. A família abre o link do GitHub Pages e digita o código da família (uma vez por aparelho).
2. A função `app` do Supabase confere o código e devolve os dados guardados no banco.
3. A família usa as 7 abas: Resumo, Poupança, Orçamento, Cronograma, Roteiro, Reservas e Dicas. Cada edição é gravada sozinha.
4. Na aba Reservas, cada hospedagem, transporte ou passeio com ingresso recebe datas, código, link, valor, situação e comprovantes. Ao marcar como Pago, o valor vira lançamento no Orçamento.
5. Toda semana a Muse envia um POST com recomendações para a função `recomendacoes`, que confere o token e grava sem duplicar.
6. Na aba Dicas, a família marca Quero visitar, Já fui ou Descartar.
7. No Roteiro, cada dia mostra onde a família dorme e as reservas do dia, e cada momento do dia (manhã, almoço, tarde, café da tarde, jantar, noite) recebe uma favorita da categoria certa.

## 2. Histórico de Versões

| Versão / Data | O que mudou |
| --- | --- |
| 2.4 / 15/12/2026 | Dia 14 (19/03/2028): Paseo de la Historieta no início da manhã, antes das 8h, seguido da Feira e do Mercado de San Telmo; rota com saída de casa por volta das 7h. Alteração aplicada direto no banco e nos valores originais; recomendações não alteradas |
| 2.3 / 15/12/2026 | Poupança: linha de presentes de casamento em jul/2027, aportes de ago/2027 a mar/2028, meta mensal = (teto − presentes − já guardado) ÷ meses sem valor, projeção de conclusão em mar/2028 e depósito extra sem datas antes de ago/2027. Celular: barra de abas com rolagem suave, rótulo Meta por mês, títulos com até 2 linhas, filtros com respiro e esfumado na borda |
| 2.2 / 15/12/2026 | Alimentação ajustada para 22 dias (R$ 3.520; total-alvo R$ 15.114, folga de R$ 886); versão exibida no rodapé; aviso "Saiu uma versão nova do app" com botão para atualizar; atualização automática 6 |
| 2.1 / 15/12/2026 | Recomendação encaixada no roteiro some do Encaixar favorita e da lista principal de Dicas, aparece no filtro No roteiro com o dia e o momento, e volta ao ser tirada do dia |
| 2.0 / 15/12/2026 | Rota pela fronteira: 22 dias (06 a 27/03), estrada Caçador a Foz, voos Puerto Iguazú a Buenos Aires e Buenos Aires a Montevidéu, volta por Puerto Iguazú e Ciudad del Este; tema visual de Foz; teto de R$ 16.000; novo orçamento (total-alvo R$ 14.794); tarefas e reservas da fronteira; avisos de malas e da cota do Paraguai nos cartões dos dias 2 e 21; atualização automática 5 |
| 1.3 / 14/12/2026 | Rota a partir da casa da tia (Comodoro Rivadavia 280, Quilmes) em cada dia de Buenos Aires, com botão para abrir no Google Maps; jantar na Cervecería Quilmes em 14/03; reservas de cartões SUBE e da cervejaria; coluna Rota na exportação; atualização automática 4 |
| 1.2 / 14/12/2026 | Buenos Aires reorganizado com El Ateneo, Basílica María Auxiliadora, Floralis Genérica, Barrio Chino, Casa Rosada, Galerías Pacífico, Calle Arroyo, Mercado de San Telmo, Recoleta, Campanópolis, Salón 1923 e tango no Michelangelo; 19 reservas iniciais; atualização automática 3 |
| 1.1 / 14/12/2026 | Aba Reservas (16 reservas iniciais), comprovantes em PDF ou foto, lançamento automático no Orçamento, Onde dormimos em cada dia, roteiro de Buenos Aires agrupado por região, Tierra Santa, Parque de la Costa, estádio do Boca e noite de milonga, segredos guardados na tabela segredos |
| 1.0 / 14/12/2026 | Primeira versão: 6 abas, tema por cidade, Supabase com código da família, endpoint da Muse, 23 recomendações iniciais, exportação em planilha e PDF, modo demonstração |

## 3. Pré-requisitos do Ambiente

| Item | Para quê | Custo |
| --- | --- | --- |
| Conta no GitHub | Hospedar o site no GitHub Pages (repositório público) | Gratuito |
| Conta no Supabase | Banco de dados e as duas funções | Plano gratuito |
| Navegador atualizado (Chrome, Edge, Safari ou Firefox) | Usar o app no celular ou no computador | Gratuito |
| Internet | Carregar e gravar dados; sem internet o app guarda as edições no aparelho até reconectar | |
| Python 3 (opcional) | Rodar o `build.py` se os arquivos de `fonte/` forem alterados | Gratuito |

O app carrega da internet: fontes do Google Fonts, ícones Tabler (jsDelivr) e, só na hora de exportar, SheetJS e jsPDF (cdnjs).

## 4. Instalação e Implantação

Não existe executável: o app é uma página HTML. Os arquivos finais já estão prontos nas pastas `site/` e `supabase/`.

### 4.1 Banco de dados (Supabase)

1. Criar o projeto `viagem-familia-2028` em supabase.com, região São Paulo.
2. Copiar o ID do projeto (Reference ID). O endereço fica `https://ID_DO_PROJETO.supabase.co`.
3. Abrir o SQL Editor, colar todo o conteúdo de `supabase/schema.sql` e executar.

### 4.2 Segredos

Na versão publicada, os segredos ficam na tabela `segredos` do banco (RLS ligado, sem acesso pela chave pública), porque o cadastro de segredos do Supabase estava pausado. As funções leem primeiro o segredo do Supabase e, se não existir, a tabela. Para usar o cadastro do Supabase, criar em Edge Functions, área Secrets:

| Segredo | Conteúdo |
| --- | --- |
| `CODIGO_FAMILIA` | O código que a família digita no app |
| `MUSE_TOKEN` | Sequência aleatória de 48 letras e números, entregue só à Muse |

### 4.3 Funções

1. Em Edge Functions, criar a função `app` pelo editor do site e colar o conteúdo de `supabase/functions/app/index.ts`.
2. Criar a função `recomendacoes` e colar `supabase/functions/recomendacoes/index.ts`.
3. Nas duas, desligar a verificação de JWT (Verify JWT). Quem confere a senha é o próprio código.
4. Fazer o deploy das duas.

### 4.4 Site (GitHub Pages)

1. No `site/index.html`, trocar a linha `const SUPABASE_URL = "";` pelo endereço do projeto, por exemplo `const SUPABASE_URL = "https://abcdefghijkl.supabase.co";`.
2. Criar o repositório público `viagem-familia-2028` no GitHub e enviar o `index.html` para a raiz.
3. Em Settings, Pages, escolher a branch `main` e a pasta raiz. O link fica `https://SEU_USUARIO.github.io/viagem-familia-2028/`.

### 4.5 Build (só se alterar a pasta fonte/)

```bash
python3 build.py
```

Gera de novo `site/index.html`, `supabase/schema.sql` e as duas funções. As recomendações iniciais ficam em `fonte/recomendacoes_iniciais.json`.

## 5. Funcionamento Detalhado e Regras de Negócio

### 5.1 Entrada

| Origem | Como entra | Onde fica |
| --- | --- | --- |
| Família | Campos editáveis das abas | Tabela `itens` (coleções config, meses, depositos, orcamento, lancamentos, tarefas, dias) |
| Família | Marcações e edições das recomendações | Tabela `recomendacoes` |
| Família | Reservas | Coleção `reservas` da tabela `itens` |
| Família | Comprovantes (PDF, JPG, PNG, WEBP, HEIC, até 6 MB) | Bucket privado `comprovantes` do Supabase Storage, pasta com o id da reserva |
| Muse | POST semanal em `/functions/v1/recomendacoes` | Tabela `recomendacoes` e registro em `envios` |
| Família | JSON colado no campo Colar atualização da Muse | Mesmo caminho do envio da Muse, com origem `colado` |

### 5.2 Processamento

Cálculos:

| Valor | Regra |
| --- | --- |
| Teto | R$ 16.000 (editável no Resumo) |
| Meta mensal | (teto menos presentes menos o já guardado nos aportes e depósitos extras) dividido pelos meses ainda sem valor lançado, de ago/2027 a mar/2028 |
| Projeção | Guardando a meta em cada mês sem valor, a poupança fecha em março de 2028; se os 8 meses já tiverem valor e ainda faltar dinheiro, o app pede um depósito extra |
| Depósito extra | Data entre 01/08/2027 e 31/03/2028 |
| Total guardado | presentes + soma dos 8 meses + depósitos extras |
| Falta guardar | teto menos total guardado (mínimo zero) |
| Situação do mês | Guardado (mês com valor), Atrasado (mês encerrado sem valor), Este mês, A vir |
| Gasto real do item | soma dos lançamentos daquele item |
| Alerta do teto | aparece quando o total-alvo ou o total gasto passa do teto |
| Contagem regressiva | até 06/03/2028 00:00 (horário do aparelho), em dias, horas, minutos e segundos |
| Etapas | dias até cada tarefa não feita e até a chegada em cada cidade |

Regras das recomendações:

1. Mesmo lugar = mesmo nome na mesma cidade, ignorando maiúsculas, acentos e espaços (campo `chave`).
2. Cidades aceitas: Montevidéu, Punta del Este, Colonia e Buenos Aires, com variações convertidas (Colonia del Sacramento, Montevideo, Punta, Casapueblo, Escobar, La Plata).
3. Categoria fora da lista ou ausente vira `outro` e gera aviso, sem bloquear o envio.
4. Lugar novo entra com o selo Novo, que some quando a aba Dicas é aberta.
5. Lugar existente: a automação atualiza só os campos que a família não editou (lista em `editados`).
6. Quero visitar, Já fui, Descartar e o encaixe no roteiro nunca são alterados pela automação.
7. Lugar excluído fica com `excluida = true` e é ignorado se chegar de novo.
8. Máximo de 50 itens por envio.

Reservas:

| Regra | Como funciona |
| --- | --- |
| Situação | A reservar, Reservado ou Pago |
| Lançamento automático | Situação Pago, valor maior que zero e item do orçamento escolhido: cria o lançamento `res-<id>` no item; qualquer outra combinação remove esse lançamento |
| Lançamento automático no Orçamento | Aparece sem campos editáveis, com a nota "vem da aba Reservas"; para mudar, edite a reserva |
| Onde dormimos | Hospedagem com check-in até a data do dia e check-out depois dele |
| Reservas do dia | Transportes e passeios com data de início igual ao dia |
| Comprovantes | Fotos acima de 1,5 MB são reduzidas para 1.800 px antes do envio; o link para abrir vale 1 hora |
| Atualização automática 5 | Na abertura, se `versao` for menor que 5: o roteiro passa a ter 22 dias; os dias de 08 a 25/03 mantêm o que foi editado (casados pela data) e os dias 1, 2, 21 e 22 recebem o conteúdo novo; itens Passagens e Transporte do orçamento só mudam se ainda estiverem com os valores antigos; entram os itens Estrada e Fronteira; as tarefas de passagens e estacionamento ganham título e observação novos; as reservas de voo e estacionamento mudam nome, datas e cidade, preservando valor, código, situação e comprovantes; reservas novas são criadas; o teto passa de 15.000 para 16.000; recomendações não são tocadas. Grava `versao: 5` |
| Atualização automática anterior | Na abertura, se `versao` for menor que 4: versões antigas (1 e 2) recebem o roteiro novo inteiro; a versão 3 mantém o que foi editado e só ganha a rota de cada dia e o jantar na cervejaria no dia 8. Reservas iniciais que faltarem são criadas. Ao final, grava `versao: 4` |

Recomendações já encaixadas: uma recomendação usada em qualquer momento do roteiro não aparece no Encaixar favorita nem nos filtros Todas, Novas e Quero visitar da aba Dicas. Ela fica no filtro No roteiro, com o dia e o momento (ex.: Dia 10, almoço). Ao tirar do dia, volta às listas.

Encaixe no roteiro (só aparecem favoritas da cidade do dia que ainda não estão no roteiro):

| Momento | Categorias |
| --- | --- |
| Manhã e tarde | passeio, parque, gratuita, criancas, outro |
| Almoço e jantar | restaurante, lanchonete, outro |
| Café da tarde | cafe, lanchonete, sorveteria, outro |
| Noite | noite, restaurante, passeio, outro |

Sincronização: cada edição é gravada cerca de 0,8 segundo depois de parar de digitar. Se a gravação falhar, fica numa fila no aparelho (`localStorage`, chave `v28_pendentes`) e é reenviada quando a internet volta. Os dados são recarregados ao abrir o app, ao voltar para ele depois de 30 segundos e ao trocar de aba depois de 1 minuto. Se duas pessoas editarem o mesmo item ao mesmo tempo, vale a última gravação.

### 5.3 Saída

| Saída | Formato | Nome do arquivo |
| --- | --- | --- |
| Exportar planilha | xlsx com 8 abas (Resumo, Poupança, Orçamento, Lançamentos, Cronograma, Roteiro, Reservas, Recomendações aprovadas) | `Viagem em familia 2028.xlsx` |
| Exportar PDF | A4 paisagem com as mesmas 8 tabelas | `Viagem em familia 2028.pdf` |
| Resposta à Muse | JSON com recebidas, novas, atualizadas, ignoradas, erros e avisos | |

### 5.4 Endpoint da Muse

```
POST https://ID_DO_PROJETO.supabase.co/functions/v1/recomendacoes
Authorization: Bearer TOKEN_SECRETO
Content-Type: application/json

{"recomendacoes":[{"cidade":"Buenos Aires","nome":"Cadore","categoria":"sorveteria","descricao":"...","custo_aproximado":"R$ 33","custo_por_pessoa_brl":33,"fonte_url":"https://...","fonte_tipo":"blog","data_pesquisa":"2026-12-21"}]}
```

Categorias: passeio, restaurante, cafe, lanchonete, sorveteria, criancas, gratuita, parque, noite. Fontes: blog, instagram, tiktok, google.

### 5.5 Tratamento de erros

| Situação | Código | O que acontece |
| --- | --- | --- |
| Token da Muse errado ou ausente | 401 | Nada é gravado |
| JSON inválido ou mais de 50 itens | 400 | Nada é gravado |
| Item sem nome ou com cidade fora da lista | 200 | O item vai para `erros`; os outros são gravados |
| Item sem categoria ou com link sem https | 200 | Gravado com `outro` ou sem link, e registrado em `avisos` |
| Código da família errado | 401 | App volta para a tela do código |
| 5 códigos errados seguidos do mesmo endereço | 429 | Bloqueio de 10 minutos |
| Sem internet | | Edições ficam na fila do aparelho; o cabeçalho mostra Sem conexão |
| Falha no banco | 500 | Mensagem com o detalhe; nada é perdido no aparelho |
| Comprovante de tipo não aceito ou maior que 6 MB | 400 | Mensagem abaixo do botão Anexar; nada é enviado |

## 6. Guia de Uso Operacional

### 6.1 Uso manual

1. Abrir o link e digitar o código da família.
2. Resumo: acompanhar a contagem, a poupança, o orçamento e as próximas etapas. Ajustar o teto e o aeroporto de saída.
3. Poupança: informar os presentes, o valor guardado de cada mês e os depósitos extras.
4. Orçamento: abrir o item e adicionar lançamentos (data, descrição, valor). Adicionar ou excluir itens.
5. Cronograma: marcar tarefas feitas, mudar datas e adicionar novas.
6. Roteiro: escolher o dia na faixa de cima, editar título, transporte e momentos, marcar feito e tocar em Encaixar favorita.
7. Reservas: filtrar por tipo ou A reservar, abrir Detalhes, preencher datas, código, link, valor e item do orçamento, anexar o comprovante e mudar a situação para Pago.
8. Dicas: filtrar por cidade, situação e categoria; marcar Quero visitar, Já fui ou Descartar; editar ou excluir.
9. Adicionar à tela inicial: no Chrome do Android, menu e Adicionar à tela inicial; no Safari do iPhone, Compartilhar e Adicionar à Tela de Início.

### 6.2 Retomada após interrupção

Se a internet cair, continue usando: as edições ficam guardadas no aparelho e são enviadas sozinhas quando a conexão voltar (o cabeçalho volta a mostrar Salvo). Se a Muse falhar num envio, peça a ela o JSON da semana e cole em Dicas, Colar atualização da Muse. Se o Supabase pausar por falta de uso, reative o projeto no painel; nenhum dado é perdido.

## 7. Configurações Avançadas e Agendamento

| Configuração | Onde | Observação |
| --- | --- | --- |
| Endereço do Supabase | `SUPABASE_URL` no início do script do `index.html` | Vazio = modo demonstração, dados só no aparelho |
| Código da família | Segredo `CODIGO_FAMILIA` | Trocar o segredo obriga todos os aparelhos a digitar o novo |
| Token da Muse | Segredo `MUSE_TOKEN` | Trocar e repassar à Muse se vazar |
| Bloqueio por tentativas | `LIMITE_FALHAS` e `ESPERA_MIN` em `fonte/app.ts` | Padrão: 5 tentativas, 10 minutos |
| Momentos e categorias | `MOMENTOS` e `CATS` no `index.html` | |
| Valores originais | função `padroes()` no `index.html` | Usados no primeiro acesso e no botão Restaurar |
| Agendamento | Feito na própria Muse (envio semanal) | O app não precisa de agendamento |

## 8. Segurança, Privacidade e Boas Práticas

- O código do site é público, mas não contém nenhum segredo: o código da família e o token ficam só no Supabase.
- As tabelas têm RLS ligado e nenhuma política, então a chave pública do Supabase não lê nada. Só as funções acessam o banco.
- As comparações de senha são feitas em tempo constante, e erros repetidos bloqueiam o endereço por 10 minutos.
- O código da família fica salvo no aparelho (`localStorage`). Em aparelho emprestado, use o botão Sair deste aparelho.
- Textos vindos da Muse são exibidos como texto, nunca como HTML, e só links https são abertos.
- Não coloque documentos, números de cartão ou dados bancários no app.
- Restaurar valores originais apaga as edições dos dois, inclusive as reservas; as recomendações são mantidas.
- Os comprovantes ficam num bucket privado e só abrem com link temporário de 1 hora, gerado pela função depois de conferir o código da família.

## 9. Solução de Problemas Comuns

| Problema | Causa provável | Solução |
| --- | --- | --- |
| Faixa amarela de modo demonstração | `SUPABASE_URL` vazio no `index.html` | Preencher o endereço do projeto e publicar de novo |
| App pede o código toda hora | Código errado ou segredo trocado | Conferir o segredo `CODIGO_FAMILIA` |
| Muitas tentativas erradas | 5 erros seguidos | Esperar 10 minutos |
| Não foi possível carregar os dados | Internet, projeto pausado ou função sem deploy | Conferir a internet, reativar o projeto e o deploy das funções |
| Muse recebe 401 | Token diferente do segredo ou sem a palavra Bearer | Conferir `MUSE_TOKEN` e o cabeçalho `Authorization: Bearer ...` |
| Muse recebe erro de CORS ou 401 sem mensagem | Verificação de JWT ligada na função | Desligar Verify JWT nas duas funções |
| Recomendação não aparece para encaixar | Não está como Quero visitar, é de outra cidade ou de categoria que não combina | Marcar Quero visitar ou ajustar a categoria em Editar |
| Recomendação ficou como Outro | Muse mandou sem categoria | Editar e escolher a categoria; pedir à Muse o campo `categoria` |
| Planilha ou PDF não baixa | Biblioteca externa bloqueada pela rede | Tentar em outra rede ou navegador |
| Reserva paga não aparece no Orçamento | Valor zerado ou item do orçamento em branco | Preencher o valor e escolher o item na reserva |
| Comprovante não abre | Link de 1 hora expirou | Fechar e abrir os Detalhes da reserva, ou tocar em Carregar |
| App no celular não mostra as mudanças | Ícone da tela inicial aponta para a prévia antiga do Claude, ou a página ficou em cache | Conferir a versão no rodapé; tocar em Atualizar agora no aviso; se aparecer a faixa de Modo demonstração, apagar o ícone e adicionar de novo a partir do link do GitHub |
| Dados diferentes entre os celulares | Um aparelho ficou sem conexão | Tocar no botão de atualizar no topo |
