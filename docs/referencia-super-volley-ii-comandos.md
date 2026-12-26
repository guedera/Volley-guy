# Super Volley II (SNES): todos os comandos

Referência de jogabilidade para o Volley Guy. Pesquisa feita em 26/12/2026.

**O jogo:** *Super Volley II* (スーパーバレーII), da Video System, saiu no Japão em 25/12/1992. Nos Estados Unidos chama-se ***Hyper V-Ball*** e foi publicado pela McO'River, com lançamento listado em junho de 1994. É o mesmo jogo, então os dois manuais valem como fonte.

## Como ler este documento

As direções são relativas à rede, porque os comandos se espelham conforme o lado da quadra:

| Símbolo | Significado | 1P (esquerda) | 2P (direita) |
|---|---|---|---|
| **REDE** | em direção à rede | → | ← |
| **FUNDO** | para longe da rede | ← | → |
| **↑ / ↓** | cima / baixo | ↑ / ↓ | ↑ / ↓ |

Cada comando traz a origem da informação:

| Marca | Origem | Confiança |
|---|---|---|
| **[JP+US]** | nos dois manuais oficiais | alta |
| **[JP]** | só no manual japonês (*Super Volley II*) | alta |
| **[US]** | só no manual americano (*Hyper V-Ball*) | alta |
| **[COM]** | sites e resenhas de jogadores | média |
| **[DED]** | dedução minha a partir das fontes | confirmar no jogo |

---

## 1. Ideia central do controle

O jogo usa **o direcional e dois botões**: B para ações normais e A para golpes especiais. A variedade vem de **quando** se aperta e de **qual direção** está pressionada naquele instante.

| O jogo faz sozinho | O jogador faz |
|---|---|
| Recepção, se o recebedor estiver no lugar certo | Posicionar o recebedor |
| Levantamento | Escolher o tipo de levantamento com o direcional |
| Corrida e salto do atacante | Acertar o tempo da batida e a direção |
| Troca do jogador controlado (indicada por cor) | Decidir quando bloquear |

**Regra de tempo:** a bola fica **vermelha** no momento certo de bater, tanto no saque quanto na cortada. [JP+US]

---

## 2. Mapa de botões (configuração padrão)

| Botão | Na partida | Nos menus | Origem |
|---|---|---|---|
| **Direcional** | Move o recebedor, escolhe o tipo de saque e de levantamento, direciona a bola | Move o cursor | [JP+US] |
| **B** | Saque, cortada, bloqueio, finta coletiva | Confirma | [JP+US] |
| **A** | Golpe especial, só no Modo Hyper | Cancela [JP] | [JP+US] |
| **X** | Igual ao B | | [JP+US] |
| **Y** | Igual ao A | | [JP+US] |
| **L** | Conselho do técnico, antes do próprio saque | Troca a página das opções | [JP+US] |
| **R** | Não é usado | Troca a página das opções | [JP+US] |
| **Select** | Substituição, antes do próprio saque | | [JP+US] |
| **Start** | Pausa | Sai das opções; na versão US, abre o menu a partir do título | [JP+US] |

Os botões podem ser remapeados em "Key Setting" / キー設定. Não é possível sair dessa tela com uma função sem botão. [JP]

---

## 3. Árvore de possibilidades

### 3.1 Partida completa

```text
PARTIDA
│
├── ANTES DO MEU SAQUE
│   ├── L ................................ conselho do técnico
│   ├── Select ........................... substituição
│   │   └── cursor + B (quem sai) → cursor + B (quem entra)
│   └── iniciar o saque → 3.2
│
├── EU SACO ............................... 3.2
│   └── a bola passa → vou para a DEFESA
│
├── DEFESA (bola com o adversário)
│   ├── BLOQUEIO: B no tempo da cortada adversária
│   │   ├── não aperto mais nada ......... bloqueio normal
│   │   ├── B de novo, ainda no ar ....... CORTADA DIRETA
│   │   └── A em vez de B ................ bloqueio Hyper (Modo Hyper) [US]
│   │
│   └── não bloqueio, ou a bola passa
│       └── RECEPÇÃO: ←/→ até o ponto de queda (sem botão)
│           ├── bem posicionado .......... passe bom → ATAQUE (3.3)
│           ├── mal posicionado .......... passe ruim
│           │   └── ←/→ até a bola para levantar (sem botão) → ATAQUE
│           ├── não alcanço .............. ponto ou saque do adversário
│           └── golpe Hyper mal recebido . jogador cai e perde resistência
│
├── ATAQUE ................................ 3.3
│
└── A QUALQUER MOMENTO
    └── Start ............................ pausa
```

### 3.2 Saque

São dois toques: o **1º** lança a bola e define o tipo; o **2º**, com a bola vermelha, bate e define a mira.

```text
SAQUE
│
├── 1º TOQUE: lançamento (direção + B)
│   │
│   ├── neutro + B ....... FLUTUANTE (por cima)
│   ├── ↓ + B ............ POTENTE (drive)
│   ├── REDE + B ......... VIAGEM (com salto)
│   ├── FUNDO + B ........ CAI-CAI (drop; despenca após a rede)
│   ├── ↑ + B ............ POR BAIXO
│   │   └── 2º toque com ↑ + B → JORNADA NAS ESTRELAS (sky-hi) [US]
│   │
│   └── Comandos secretos, só nos modos Mundiais [COM]
│       ├── ↖ + B ........ depois ↙ + B
│       └── ↗ + B ........ depois ↘ + B
│           (qual saque sai depende do lado; ver 4.1)
│
├── 2º TOQUE: batida (bola vermelha)
│   ├── B ................ saque normal
│   │   └── ←/→ .......... muda o ponto de queda
│   └── A ................ SAQUE HYPER do jogador (Modo Hyper, gasta SP)
│
└── RESULTADO
    ├── dentro ........... segue o rali
    └── fora ou na rede .. perde o saque
```

### 3.3 Ataque: do passe à cortada

O jogador toma até quatro decisões em sequência.

```text
ATAQUE
│
├── MOMENTO 1: ANTES de o recebedor tocar na bola
│   └── segurar ↑ .................. prepara ATAQUE ABERTO
│       ├── não aperto B ........... CORTADA ABERTA
│       └── B após a recepção ...... FINTA COLETIVA
│                                    (um colega salta como isca e outro ataca)
│
├── MOMENTO 2: DEPOIS da recepção, ANTES do levantamento
│   ├── segurar ↓ .................. bola baixa → ATAQUE RÁPIDO [US]
│   ├── B antes do levantamento .... ATAQUE RÁPIDO [JP]
│   ├── segurar ↑ .................. bola alta → ATAQUE RETARDADO
│   ├── segurar FUNDO .............. ATAQUE DE FUNDO
│   └── nada ....................... levantamento automático
│
├── MOMENTO 3: SÓ se o levantador levantar SALTANDO
│   └── REDE + B ................... ATAQUE DO LEVANTADOR (bola de segunda)
│
└── MOMENTO 4: a batida (bola vermelha; corrida e salto automáticos)
    ├── B .......................... cortada
    │   ├── ← ou → ................. muda o ponto de queda
    │   ├── ↓ ...................... batida mais forte [COM]
    │   └── ↖, ↑ ou ↗ .............. LARGADA (encobre o bloqueio)
    ├── A .......................... CORTADA HYPER do jogador (Modo Hyper, gasta SP)
    └── fora do tempo .............. efeito não documentado (seção 8)
```

### 3.4 Menus

```text
TÍTULO
└── MENU PRINCIPAL (direcional move, B confirma, A cancela)
    ├── 1P (contra a CPU) ─┐
    ├── 2P (contra amigo) ─┼── Mundial Masculino (12 seleções)
    ├── Assistir (CPU×CPU)─┘   Mundial Feminino (8 seleções)
    │                          Modo Hyper (8 equipes)
    │                          └── ou equipe própria (até 4 por modo)
    ├── Continuar ............ bateria no cartucho (JP) / senha (US)
    ├── Opções ............... seção 7
    ├── Criar equipe ......... seção 7
    ├── Instruções na tela ... demonstração dos golpes [JP]
    └── Configurar botões
```

---

## 4. Tabelas de comandos

### 4.1 Saques

| Saque | 1º toque | 2º toque (bola vermelha) | Característica | Nome JP / US | Origem |
|---|---|---|---|---|---|
| Flutuante | B | B | Básico | フローター / Overhand | [JP+US] |
| Por baixo | ↑ + B | B | Mais fácil de manter dentro; bom para quem saca mal | アンダーハンド / Underhand | [JP+US] |
| Potente | ↓ + B | B | Rasante à rede, difícil de receber | ドライブ / Power | [JP+US] |
| Viagem | REDE + B | B | Indicado para bons sacadores | ジャンピング / Jump | [JP+US] |
| Cai-cai | FUNDO + B | B | Despenca logo depois da rede | ドロップ / Drop | [JP+US] |
| Jornada nas estrelas | ↑ + B | **↑ + B** | Sobe muito e cai rápido | — / Sky-Hi | [US] |
| Hyper | A | A | Depende do jogador; gasta SP | 必殺サーブ / Hyper Serve | [JP+US] |

Em todos, o direcional ajusta o ponto de queda depois do lançamento. [JP+US]

Os manuais só dizem para usar o A no saque Hyper. Não detalham se ele vale no 1º toque, no 2º ou nos dois. [DED]

**Comandos secretos:** liberam dois saques Hyper nos modos Mundiais. [COM]

| Saque | 1P | 2P |
|---|---|---|
| Tornado | ↖ + B, depois ↙ + B | ↗ + B, depois ↘ + B |
| Ilusão (bola dividida) | ↗ + B, depois ↘ + B | ↖ + B, depois ↙ + B |

O limite de uso diverge: um site diz uma vez por **set**; um blog que testou o comando diz uma vez por **partida**.

### 4.2 Recepção e levantamento

| Ação | Comando | Observação | Origem |
|---|---|---|---|
| Receber | ←/→ até o ponto de queda | Sem botão; uma seta indica o local [COM] | [JP+US] |
| Levantar após passe bom | nenhum | Automático | [JP] |
| Levantar após passe ruim | ←/→ até a bola | Sem botão | [JP] |
| Levantamento alto | ↑ | Gera o ataque retardado | [JP+US] |
| Levantamento baixo | ↓ | Gera o ataque rápido | [JP+US] |
| Levantamento para o fundo | FUNDO | Gera o ataque de fundo | [JP+US] |

### 4.3 Ataques

| Ataque | Comando | Quando | Para que serve | Nome JP / US | Origem |
|---|---|---|---|---|---|
| Aberto | segurar ↑ | antes de o recebedor tocar | Opção mais segura sob pressão | オープン / Open Spike | [JP+US] |
| Rápido | segurar ↓ [US] ou B [JP] | após a recepção, antes do levantamento | Ataca antes de o bloqueio se armar | クイック / Quick Set | [JP+US] |
| Retardado | segurar ↑ | antes de o levantador tocar | Quebra o tempo do bloqueio | 1人時間差 / Delayed Spike | [JP+US] |
| Finta coletiva | segurar ↑, depois B | ↑ antes da recepção, B depois dela | Um colega salta como isca | 時間差 / Fake Spike | [JP+US] |
| De fundo | segurar FUNDO | após a recepção | Um jogador de trás ataca | バックアタック / Back Row Spike | [JP+US] |
| Do levantador | REDE + B | só em levantamento com salto | Surpresa no segundo toque | ツースパイク / Surprise Spike | [JP+US] |
| Direta | B, B | no salto do bloqueio | Rebate com mais controle que o bloqueio | ダイレクト / Direct Spike | [JP+US] |
| Largada | ↑ (ou ↖ ↗) + B | na batida | Encobre o bloqueio | フェイント / Dink | [JP+US] |
| Hyper | A | na batida | Depende do jogador; gasta SP | 必殺スパイク / Hyper Spike | [JP+US] |

As diagonais da largada aparecem só no manual japonês.

### 4.4 Defesa na rede

| Ação | Comando | Observação | Origem |
|---|---|---|---|
| Bloqueio | B no tempo da cortada adversária | Um ou dois jogadores da frente saltam [US] | [JP+US] |
| Cortada direta | B de novo durante o salto | Transforma o bloqueio em ataque | [JP+US] |
| Bloqueio e salto Hyper | A | Citados só no mapa de botões, sem explicar o efeito | [US] |

A CPU não bloqueia pelo jogador: sem apertar o botão, ninguém salta. [COM]

---

## 5. Modo Hyper: golpes especiais

Cada jogador tem **um saque e uma cortada** Hyper fixos. O comando é sempre **A** (ou Y); o que muda é quem está com a bola.

| Saque (nome JP) | Nome US | Efeito | SP |
|---|---|---|---:|
| Vanish | Mystery | A bola some durante a trajetória | 300 |
| Illusion | Split | A bola se divide em três | 300 |
| Tornado | Tornado | Ziguezague | 200 |
| Boomerang | Boomerang | Parece ir para fora e volta | 500 |
| Knuckle | Flash | Muito mais rápida que o normal | 250 |
| Hopping | Bop | Dá um salto no meio da queda | 150 |

| Cortada (nome JP) | Nome US | Efeito | SP |
|---|---|---|---:|
| VTOL | Sharp | Voa na horizontal e cai na vertical | 350 |
| Illusion | Split | A bola se divide em três | 200 |
| Hurricane | Tornado | Ziguezague | 150 |
| Shuttle | Sky-Hi | Sobe até o teto e cai rápido | 200 |
| Knuckle | Flash | Muito mais rápida que o normal | 250 |
| K.O. | K-O | Nocauteia quem recebe | 500 |

Os custos em SP vêm do manual **americano**. O japonês diz que o custo varia, mas não traz a tabela.

**Recursos do modo:**

- **SP:** aparece na parte de baixo da tela. O manual US diz que sobe a cada ponto marcado; o JP diz apenas que se recupera aos poucos.
- **Resistência (En/Lf):** cai quando o jogador falha ao receber um golpe. Volta a cada set.
- **Resistência zerada:** o jogador sai até o fim da partida. Entra um reserva fraco, sem golpe Hyper. [JP]
- **Leitura do adversário:** a pose do lançamento e o SP gasto revelam qual saque Hyper vem. [JP]

---

## 6. Regras que afetam os comandos

- **Vôlei de 6 [JP]:** a tela mostra no máximo quatro por equipe, porque os três recebedores aparecem como um só. Isso explica sites que descrevem o jogo como 4×4. [DED]
- **Funções:** **O** faz os ataques abertos, **Q** os rápidos e **S** levanta. Quem vai para o fundo vira recebedor automaticamente. [JP]
- **Pontuação [JP]:** set de 15 com vantagem no saque (só pontua quem saca). No 14–14 é preciso abrir dois pontos, mas em 16–16 vence quem fizer o 17º. O set final e as partidas de um set usam ponto por rali.
- **Bola na linha de fundo:** vale como dentro. [JP]
- **Visão lateral:** não há mira em profundidade, só curto ou longo. [COM]

---

## 7. Opções e criação de equipe

| Opção | JP | US |
|---|---|---|
| Nível da CPU | 1 a 4 | Easy / Normal / Hard |
| Sets | 1, 3 ou 5 | 1, 3 ou 5 |
| Pontos iniciais (handicap) | 0 a 10 | 0 a 10 |
| Velocidade da bola | 1 a 4 | Slow / Normal / Fast |
| Técnico | com / sem | com / sem |
| SP inicial | 0 a 1.000 | 0 a 1.000, de 100 em 100 |
| Aumento de SP | 0 a 500% | 0 a 500 por ponto, de 50 em 50 |

**Atributos dos 8 jogadores da equipe própria:**

| Sigla | Atributo | Faixa [US] |
|---|---|---|
| Sp, Se, Re, Bl | Cortada, saque, recepção, bloqueio | 5 a 16 |
| Jp, Ba, Pb | Salto, ataque de fundo, capacidade de vencer o bloqueio | 1 a 8 |
| En | Resistência (Hyper) | 30 a 50, de 5 em 5 |
| Se / Sp especiais | Saque e cortada Hyper (Hyper) | escolha de 1 de cada |

Há 25 pontos extras para distribuir nos modos Mundiais e 30 no Hyper. [US]

---

## 8. Divergências e pontos em aberto

**Os dois manuais descrevem de forma diferente:**

| Tema | Japonês | Americano | Leitura provável [DED] |
|---|---|---|---|
| Ataque rápido | B antes do levantamento | Segurar ↓ após a recepção | O ↓ pede bola baixa e o B faz o atacante rápido saltar. Se o ataque aberto já foi escolhido, esse salto vira isca |
| Jornada nas estrelas | Não aparece | ↑+B, ↑+B | Deve existir nas duas versões; não confirmado |
| Bloqueio e salto Hyper | Não aparece | Botão A | Efeito desconhecido |
| Perda de resistência | Saques e cortadas | Só cortadas | Vale a versão japonesa, mais completa |

**Nenhuma fonte responde; é preciso testar no jogo:**

1. Quantos quadros dura a janela da bola vermelha.
2. O que acontece ao errar o tempo ou não apertar nada na cortada. Um jogador cita devoluções em arco, sem dar o comando.
3. Se ← e → significam exatamente curto e longo na mira.
4. Se dá para combinar o golpe Hyper com direção ou com o tipo de saque.
5. Se existe comando de mergulho. Nenhuma fonte cita um, embora o manual japonês mostre a animação.
6. O que determina se o levantador salta, condição para o ataque dele.

**Fontes que não consegui abrir:** o FAQ e as dicas do GameFAQs, a cópia de um FAQ no Video Games Museum, o RetroAchievements e o Giant Bomb. Pode haver detalhes extras neles.

---

## 9. Fontes

**Oficiais**

- [Manual japonês de *Super Volley II*, digitalizado](https://gamemanual.midnightmeattrain.com/entry/%E3%82%B9%E3%83%BC%E3%83%91%E3%83%BC%E3%83%90%E3%83%AC%E3%83%BC%E2%85%A1) (controles: p. 4–5; técnicas: p. 12–15; Hyper: p. 16–18 e 21; regras: p. 22)
- [Manual americano de *Hyper V-Ball*, no Internet Archive](https://archive.org/details/hyper-v-ball-usa) (controles: p. 3; golpes: p. 8–11; Hyper: p. 12–13; equipes: p. 14)

**Comunidade**

- [super-famicom.jp](https://www.super-famicom.jp/data/su/su_0120.html): data de lançamento, comandos secretos e resenhas
- [Blog de jogos retrô no Ameblo](https://ameblo.jp/gzzms1126/entry-12856921633.html): teste do jogo e dos comandos secretos
- [Dicionário de golpes especiais](https://hissatuwaza.kill.jp/setume/sbare-2.htm): confirma os 12 golpes Hyper
- [Almar's Guides](https://almarsguides.com/retro/walkthroughs/snes/games/hyperv-ball/misc/controls/): resumo dos controles americanos
- [WikiNerd](https://www.wikinerd.com.br/jogos/hyper-v-ball): comportamento dos colegas no bloqueio
- [Chromagi](https://chromagi.com/nintendo/sfc-snes/shvc-vb?lang=en): equivalência entre os títulos; descreve o jogo como 4×4
- [GameFAQs, ficha do jogo](https://gamefaqs.gamespot.com/snes/588380-hyper-v-ball): lançamento americano, visto só no resultado de busca
