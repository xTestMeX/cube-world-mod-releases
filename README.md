# Cube World Mod

Joga **Cube World Alpha de 23/07/2013** a solo ou em cooperativo com 11 classes, masmorras no deserto e na neve e expedições de 110 rondas.

## Descarregar

<!-- preview:start -->
**Preview .287** · Mod `0.37.0-coop.preview.287` · Launcher `0.2.287`

[**Windows x64 (.exe)**](https://github.com/xTestMeX/cube-world-mod-releases/releases/download/0.37.0-coop.preview.287/CubeWorldMod-Windows-x64.exe) · [**Linux x64 (.AppImage)**](https://github.com/xTestMeX/cube-world-mod-releases/releases/download/0.37.0-coop.preview.287/CubeWorldMod-Linux-x64.AppImage)

[Notas e pacotes](https://github.com/xTestMeX/cube-world-mod-releases/releases/tag/0.37.0-coop.preview.287) · [SHA256SUMS](https://github.com/xTestMeX/cube-world-mod-releases/releases/download/0.37.0-coop.preview.287/SHA256SUMS) · [Código-fonte](https://github.com/xTestMeX/cube-world-mod-releases/releases/download/0.37.0-coop.preview.287/cube-world-0.37.0-coop.preview.287-sources.zip)
<!-- preview:end -->

[Instalação](#instalação) · [Classes e habilidades](#classes-e-habilidades) · [Arcanist](#arcanist) · [Bosses](#bosses) · [Expedições](#expedições) · [Histórico](#histórico)

## Instalação

1. Guarda uma cópia dos mundos e das personagens. Fecha o jogo e o servidor.
2. Descarrega o launcher para o teu sistema. Em Linux, dá permissão de execução ao AppImage nas propriedades do ficheiro.
3. Indica a pasta da tua instalação original. O launcher verifica os executáveis e prepara uma cópia isolada. Se já tens o launcher, escolhe **Procurar atualizações** e volta a abri-lo depois de atualizar.
4. Para jogar em grupo, confirma que o anfitrião e todos os convidados usam as mesmas versões do mod e do launcher. Inicia uma nova sessão depois da atualização.

**O cooperativo está em testes.** Cada jogador precisa da sua própria cópia compatível. Os pacotes excluem Cube.exe, Server.exe, bases de dados originais e gravações. O launcher é x64 e as DLLs do jogo são x86. O projeto Vulkan é separado.

<!-- guide:start -->
<!-- guide-sha256 ec33cb53cae2a4c569aea48787efa6aa8f783f71993200135863bc635c72f8b1 -->
## Classes e habilidades

Abre **X** para distribuir pontos. **M1** e **M2** são os botões esquerdo e direito do rato. As teclas **1 a 4** ativam as habilidades aprendidas. Nas classes originais, M1 e M2 dependem da arma.

### Guerreiro

Escolhe a especialização em X e confirma com **Learn**. A tecla 4 conserva os pontos ao mudares de especialização. As descrições mostram o nível 1. As duas opções partilham a recarga, que começa ao ativar.

| Especialização | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Guardian | Smash | Cyclone | Bulwark | **Luta pela Sobrevivência** — Durante 6 s, cada golpe que te causa dano reduz em 1,12 s a recarga restante de Smash (1) e Cyclone (2). |
| Berserker | Smash | Cyclone | War Frenzy | **Dor Convertida** — Durante 6 s, cada golpe que te causa dano soma 168% do teu ataque. Ao 4.º golpe, a explosão atinge os inimigos num raio de 12 m. Com 1 a 3 golpes, só ocorre ao fim dos 6 s. |

Cada golpe recebido acende um cristal do Berserker. Sem golpes, não há explosão. A recarga base é de **14 s**. No Guardian, a redução só afeta recargas em curso.

| Nível | Guardian · recarga | Redução por golpe | Berserker · recarga | Dano por cristal | Explosão completa |
|---|---:|---:|---:|---:|---:|
| 1 | 11,52 s | 1,12 s | 13,44 s | 168% | 672% |
| 10 | 7,2 s | 2,2 s | 8,4 s | 330% | 1320% |
| 20 | 7,2 s | 3,4 s | 8,4 s | 510% | 2040% |

### Arqueiro, Mago e Ladino

| Classe | Especialização | Habilidades originais | Tecla 4 |
|---|---|---|---|
| Arqueiro | Scout | Kick, Retreat, Scout's Swiftness | **Rajada Implacável** — Disparas 7 flechas em 0,625 s. Começas com 55% do ataque. Cada acerto conta para o combo e reforça a próxima flecha até 125%. Se falhares, voltas aos 55%. |
| Arqueiro | Sniper | Kick, Retreat, Aim | **Disparo do Carrasco** — Puxas o arco durante 2 s. As três flechas somam 500% do ataque mais 5% da vida máxima do alvo (2% contra chefes). O impacto conta uma vez para o combo e atordoa inimigos comuns durante 1,8 s. |
| Mago | Fire Mage | Mana Shield, Teleport, Fire Explosion | **Phoenix Reincarnation** — A fénix mergulha 3 vezes. Cada mergulho causa 100% do ataque mágico. Passados 2 s, renasce maior, explode com 150% e procura outro alvo. Ambos os golpes atingem 4 m em redor. Alcance inicial de 36 m. Recarga de 24 s. |
| Mago | Water Mage | Mana Shield, Teleport, Healing Stream | **Water Bounce** — Após o primeiro impacto, a esfera dá 3 saltos com 0,4 s de intervalo. Prefere novos alvos. O dano num raio de 3 m desce de 100% até 70% do ataque mágico. As poças de 2 m curam 2% da vida máxima por segundo durante 2 s. A cura não acumula. Alcance inicial de 36 m. Recarga de 18 s. |
| Ladino | Assassin e Ninja | Intercept, Sneak, Camouflage e Shuriken Attack, conforme a especialização | **Passo sombrio** — Avanças pelas sombras e os próximos três acertos causam dano extra. |

Os valores do Mago na tabela são de nível 1. Water Bounce dá **3, 4, 5, 6 e 7 saltos** nos níveis **1, 5, 10, 15 e 20**. Contra um único inimigo a esfera ressalta na vertical. Em Phoenix Reincarnation, cada nível adicional aumenta o dano do mergulho em 5 pontos percentuais e o do renascimento em 7,5.

As passivas originais incluem Berserker Rage, Toughness e Barricade no Guerreiro, Intuition e Hit Series no Arqueiro, Fire Spark e Torrent no Mago e Way of the Shadows, Counter Strike e Elusiveness no Ladino. A árvore comum inclui Pet Master, Riding, Climbing, Hang Gliding, Swimming e Sailing.

### Classes adicionais

| Classe | M1 | M2 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|
| Vampiro | Golpe Vampírico | Rasgo Carmesim ou Rodopio Sangrento | Explosão de Sangue | Lança de Sangue | Névoa Sanguínea | Correntes de Sangue |
| Necromante | Dardo Necrótico | Ordem de Caça | Erguer Esqueleto | Detonar Servo | Maldição | Exército dos Mortos |
| Myers | Massacre | Agarrar e lançar | Espreitar | Pesadelo | A Encarnação do Mal | Ele Nunca Morre (automática) |
| Santa | Combo da placa | Lançar presente | Paragem Obrigatória | Expresso Polar | Chuva de Presentes | Noite de Natal |
| Druida | Seiva Viva | Crista de Espinhos | Nó de Sarça | Flor da Aurora | Lobo da Lua | Urso da Serra |
| Steve | Combo de espada | Ender Baseball | Creeper Delivery | Fishing Accident / Porkchop Delivery | Pillar of Doom / Diamond Sword Flex | TNT Juggler |
| Arcanist | Ataque do par | Ataque secundário | Domínio 1 | Domínio 2 | Domínio 3 | Domínio 4 |

- **Vampiro** — Carrega M2 com as Garras Carmesim ou avança em rodopio com a Lâmina Sanguínea. A explosão recupera vida, a lança atravessa inimigos e as correntes imobilizam o alvo. Usa Shift para descer enquanto flutuas.
- **Necromante** — Usa o Cajado do Ossário. Dispara até 50 m e dirige os servos com M2. Gasta Almas para erguer esqueletos ou sacrifica um deles perto do alvo. O Exército invoca três legionários sem gastar Almas.
- **Myers** — A Lâmina de Haddonfield acumula até cinco marcas de sangramento. Mantém M2 para agarrar e larga para lançar. Espreitar coloca-te atrás do alvo. Ele Nunca Morre dá-te uma segunda vida automaticamente.
- **Santa** — Equipa a placa Santa Stop Here. Congela inimigos próximos, voa no trenó e prime 2 novamente para o lançar. Aponta a chuva até 10 m. A aurora acompanha-te, cura aliados e fere inimigos.
- **Druida** — Equipa um cajado e deixa a outra mão livre. Acumula até três Sementes para reforçar M2. A Flor cura até quatro jogadores. Durante 8 s, o Lobo usa **Garras Gémeas** e **Presa da Lua** e o Urso usa **Patada** e **Voz da Serra**. Repete a tecla para regressar.
- **Steve** — O quarto golpe do combo é crítico. M2 teletransporta-te com a pérola. Toca em 2 para usar o anzol ou mantém para montar. Toca em 3 para subir num pilar ou mantém para defender. Cada quatro acertos com dano dão um bloco. Cinco blocos reforçam a próxima habilidade de 1 a 4.

<details>
<summary>Necromante · habilidades ao nível 1</summary>

- **Erguer Esqueleto** — Tecla 1, com o Cajado do Ossário. Gasta 1 Alma para erguer um esqueleto por 90 s. Máximo de três, incluindo o Guardião gratuito. Novos servos: vida e dano +5%. Recarga: 1,47 s.
- **Detonar Servo** — Tecla 2, com o cajado. Sacrifica o servo mais perto do alvo apontado (ou de ti, sem alvo). A explosão fere inimigos a 6 m e devolve 1 Alma. Dano: 210% do ataque. Recarga: 9,8 s.
- **Maldição** — Tecla 3, com o cajado. Aponta a um inimigo até 30 m: amaldiçoa-o e aos inimigos a 5 m dele. Não causa dano imediato; aumenta os golpes teus e dos teus esqueletos enquanto a marca durar. Dano recebido: +21% por 6,2 s. Recarga: 14,7 s.
- **Exército dos Mortos** — Tecla 4, com o cajado. Invoca 3 legionários mais fortes, sem gastar Almas e além dos 3 servos normais. Desaparecem no fim da duração. Duração: 20,5 s. Vida e dano: +5%. Recarga: 88,2 s.

</details>

<details>
<summary>Myers · habilidades ao nível 1</summary>

- **Espreitar** — 1: aparece atrás do alvo até 25 blocos. A explosão de sombras causa dano ao alvo e metade aos inimigos visíveis num raio de 3 blocos. Próximo golpe crítico. Se o alvo morrer em 3 s, recuperas a habilidade. Recarga: 9,8 s.
- **Pesadelo** — 2: aterroriza inimigos próximos por 8 s. Perdem 60% de velocidade e 30% de defesa. Recuperas 5% de vida por abate. Recarga: 24,5 s.
- **A Encarnação do Mal** — 3: por 15 s, +60% de dano, +40% de movimento, +50% de velocidade de ataque e imunidade à morte e efeitos negativos. Cada abate prolonga 1 s, até 25 s. Recarga: 88,2 s.
- **Ele Nunca Morre** — Automática: ao sofrer dano fatal, cais durante 3 s e regressas com 50% de vida, assustando os inimigos próximos. O espaço 4 mostra a recarga. Recarga: 176,4 s.

</details>

<details>
<summary>Santa · habilidades ao nível 1</summary>

- **Paragem Obrigatória** — Tecla 1 com a placa Santa Stop Here. Bate com a placa e congela inimigos até 5 m à tua volta. Chefes resistem ao gelo. Potência: 104%. Recarga: 11,76 s.
- **Expresso Polar** — Tecla 2 com a placa Santa Stop Here. Voa a 32 m/s. Após 5 s, gasta 20% de stamina por segundo até esgotar. Guia com a mira, sobe com Espaço e desce com Shift. Prime 2 para lançar o trenó até 42 m (raio de 5 m). Potência: 104%. Recarga: 14,7 s.
- **Chuva de Presentes** — Tecla 3 com a placa Santa Stop Here. Aponta aos teus pés ou até 10 m de distância. Três vagas de presentes explodem no ponto da mira, num raio de 5 m. Potência: 104%. Recarga: 17,64 s.
- **Noite de Natal** — Tecla 4 com a placa Santa Stop Here. Cria uma aurora de 8 m à tua volta. Seis pulsos ferem inimigos e curam aliados próximos. Potência: 104%. Recarga: 47,04 s.

</details>

<details>
<summary>Druida · habilidades ao nível 1</summary>

- **Nó de Sarça** — Aponta até 24 blocos. Prende até 3 inimigos num raio de 3 blocos. Ganhas 1 Semente se prenderes pelo menos um. Os chefes resistem. Recarga de 12 s.
- **Flor da Aurora** — Cura-te a ti e aos aliados feridos até 7 blocos. Gasta todas as Sementes. Cada uma cura mais 2% da vida máxima. Com 3, reduz em 4 s a recarga restante de cada forma. Recarga de 16 s.
- **Lobo da Lua** — Durante 8 s corres 25% mais depressa em terra. M1 ataca a cada 0,30 s à velocidade base. O segundo golpe no mesmo alvo causa mais 20% de dano. A Presa da Lua (M2, 2,5 s de recarga) avança ao acertar e causa mais 25% contra alvos abaixo de 35% de vida. Com 3 Sementes, o limiar sobe para 60%. Recarga de 18 s.
- **Urso da Serra** — Durante 8 s resistes a golpes. A Patada (M1) atinge até 3 inimigos e gera 2 Sementes se ferir pelo menos 2. A Voz da Serra (M2) atordoa até 3 inimigos comuns durante 2,5 s. O raio passa de 3 para 5 blocos com 3 Sementes. Recarga de 18 s.

</details>

<details>
<summary>Steve · habilidades ao nível 1</summary>

- **Creeper Delivery** — Prime 1 para enviar o rastreador. Sobe degraus e procura outro alvo se ficar preso. Só explode ao tocar num inimigo ou ao fim de 3 s. Raio de 6 m. Recarga de 18 s.
- **Fishing Accident** — Toca em 2 para puxar um alvo até à espada (25 m). Contra um chefe, és tu que te aproximas. Mantém 2 por 250 ms para Porkchop Delivery. Usa WASD durante 6 s a 8 m/s e larga para travar. Podes usar M1 e a tecla 1. Recarga de 8 s ao tocar e 18 s ao manter.
- **Pillar of Doom** — Toca em 3 para subir num pilar. Aterras aos 960 ms. Mantém 3 por 250 ms para Diamond Sword Flex. Sofres menos 40% de dano durante 2 s. Após 1 s já podes usar M1. No fim, afastas inimigos e reforças os 4 acertos seguintes de M1. Recarga de 15 s ao tocar e 20 s ao manter.
- **TNT Juggler** — Toca em 4 para lançar 5 cargas. Mantém 4 para apontar até 20 m e larga para lançar. A primeira sai aos 80 ms, as outras a cada 185 ms. O raio é de 4 m e passa a 6 m na última carga lançada. Recarga de 25 s.

</details>

<details>
<summary>Arcanist · habilidades ao nível 1</summary>

- **Domínio 1** — Melhora o poder 1 nos 10 conjuntos de anéis. Dano 62,78% e recarga 118,61% face ao nível 50.
- **Domínio 2** — Melhora o poder 2 nos 10 conjuntos de anéis. Dano 62,78% e recarga 118,61% face ao nível 50.
- **Domínio 3** — Melhora o poder 3 nos 10 conjuntos de anéis. Dano 62,78% e recarga 118,61% face ao nível 50.
- **Domínio 4** — Melhora o poder 4 nos 10 conjuntos de anéis. Dano 62,78% e recarga 118,61% face ao nível 50.

</details>

### Arcanist

Começas com Vento e Gelo equipados e seis anéis na mochila. Os quatro elementos formam **10 conjuntos com 60 feitiços**. A ordem dos anéis é indiferente. Nas linhas com um só elemento, equipa dois anéis iguais para obteres o bónus.

M1 e M2 estão disponíveis de início. Investe um ponto no Domínio 1 e confirma com **Learn**. Cada domínio seguinte exige cinco pontos no anterior e um no próprio. Cada ponto melhora a mesma tecla nos dez conjuntos, até 50 pontos por domínio.

| Elementos | M1 | M2 | 1 | 2 | 3 | 4 | Bónus com dois |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Vento | Wind Bolt | Wind Burst | Wind Dash | Air Walk | Cyclone | Twister | Ventania |
| Gelo | Ice Bolt | Glacial Impact | Frost Nova | Ice Prison | Absolute Zero | Blizzard | Armadura de gelo |
| Relâmpago | Lightning Bolt | Thunder Strike | Chain Lightning | Electric Field | Thunderstorm | Tesla Nova | Sobrecarga |
| Trevas | Shadow Strike | Dark Eruption | Soul Rupture | Dark Sacrifice | Annihilation | Soul Reaper | Glass cannon |
| Vento + Trevas | Shadow Gale | Phantom Impact | Shadow Step | Dark Pursuit | Oblivion Rush | Reaper Scythes | Predador |
| Vento + Gelo | Frost Wind Bolt | Frozen Barrage | Frost Dash | Arctic Cage | Glacial Maelstrom | Polar Breath | Nevasca |
| Vento + Relâmpago | Static Bolt | Thunderclap | Volt Rush | Magnetic Field | Supercell | Storm Aegis | Tempestade veloz |
| Gelo + Trevas | Shadow Frost Bolt | Abyssal Shatter | Frozen Curse | Black Ice Prison | Oblivion Frost | Abyssal Tomb | Gelo negro |
| Gelo + Relâmpago | Frost Spark | Electrocrystal Impact | Frozen Pulse | Conductive Chains | Cryo Tempest | Flash Freeze | Supercondutor |
| Relâmpago + Trevas | Dark Spark | Void Thunder | Soul Discharge | Oblivion Field | Cataclysm | Void Rift | Energia sombria |

## Bosses

Explora zonas novas para encontrares as estruturas recentes. As zonas já guardadas conservam as suas plantas. Sobe à varanda da Torre de Vigia para revelar masmorras próximas no mapa.

| Boss | Onde encontrar | Como reagir |
|---|---|---|
| Zarakh, a Tecelã das Dunas +1 | Ninho das Dunas, deserto | Procura a aranha dourada na fachada. Sai da trajetória do arpão para evitar o puxão e a mordida. |
| Azrakh, o Faraó Corrompido +4 | Sepulcro das Dunas, deserto | O fumo preto revela o verdadeiro faraó na Miragem. Na Ira, protege-te atrás de um obelisco. |
| Rei do Inverno Eterno | Fortaleza dos Gigantes, neve | Quando se apagarem três braseiros, corre para o que ficou aceso. A cor do gelo muda aos 50% e 25% de vida. |
| Ymir, Titã Esquecido +3 | Santuário de Ymir, neve | A Deriva Continental quebra até três placas. Se caíres, procura as escadas nas bacias. |
| Veyr, o Devorador das Nevascas +4 | Olho da Nevasca, neve | A perseguição acelera aos 70%, 35% e 10% de vida. Guarda uma esquiva para o fim de cada sequência. |
| The All Eyes +4 | Observatório de Vidro, bioma de areia | Escreve `/alleyes` para viajar a solo ou localizar a escada como anfitrião em COOP. Vira costas ao Olhar Petrificante. Na Miragem, ataca o olho com a íris em brasa. Salta a última onda do Juízo. |
| Vhalgor, o Sol Negro +5 | Caldeira do Sol Negro, bioma de fogo | Usa `/vhalgor` para viajar a solo ou localizar a escada como anfitrião em COOP. Aos 20%, esconde-te atrás de um obelisco. Depois das três ondas, ataca o núcleo durante seis segundos para causar o dobro do dano. |

<details>
<summary>Ver as habilidades dos bosses</summary>

- **Zarakh, a Tecelã das Dunas +1** — Teia de Captura, Campo de Teias, Emboscada Subterrânea, Casulo da Morte, Guilhotina de Seda, Arpão Subterrâneo, Rotação Tecelã, Marioneta de Seda, Muda de Pele, Domínio da Tecelã.
- **Azrakh, o Faraó Corrompido +4** — Lâminas de Areia, Sepultura de Areia, Mãos do Deserto, Tempestade de Areia, Estacas de Areia, Maré de Areia, Miragem, Caixão de Areia, Serpente de Areia, Ira do Faraó.
- **Rei do Inverno Eterno** — Sentença Partida, Lua de Vidro, Rompe-Muralhas, Dobre dos Sinos, Procissão das Brasas, Prisão Glacial, Execução Invernal, Fúria Eterna, Lâminas da Coroa.
- **Ymir, Titã Esquecido +3** — Falha Gémea, Monólito Glacial, Mil Agulhas, Investida Titânica, Deriva Continental, Mão do Abismo, Marcha dos Cataclismos, Palmas da Extinção, Avalanche, Último Batimento.
- **Veyr, o Devorador das Nevascas +4** — Investida Fantasma, Serra Glacial, Garras da Extinção, Caçador da Nevasca, Espelhos do Inverno, Caçada Implacável, Espectro Polar, Ricochete de Cristal, Predador do Gelo, Zero Absoluto.
- **The All Eyes +4** — Raio da Aniquilação, Olhar dos Cem Olhos, Vigilantes Subterrâneos, Vórtice Devorador, Empalamento Subterrâneo, Olhar Petrificante, Tempestade dos Mil Olhos, Enxame Ocular, Erupção de Vidro, Caçada Orbital, Miragem Abissal, Esmagamento Orbital, Juízo dos Mil Olhos.
- **Vhalgor, o Sol Negro +5** — Castigo Divino, Execução Solar, Divisor de Mundos, Apocalipse Vulcânico, Aniquilação Orbital, Cataclismo Infernal, Sol Negro, Extinção, Rutura Continental, Supernova.

</details>

### Floresta Amaldiçoada · nível 30+

Nas terras verdes, procura copas azul-esverdeadas e solo violeta. Usa `/floresta` para localizar o santuário e `/dia` para acertar o relógio nas 08h00. Em COOP clássico, estes comandos ficam a cargo do anfitrião.

Há 75 variantes com nível mínimo de 30. Ao nível 26 infliges 30% do dano habitual, ao nível 27 infliges 50% e ao nível 30 recuperas o dano normal. Procura os reforços +2 no coração da floresta se já estiveres perto do nível 50. O equipamento das variantes e dos baús tem **Power 60**.

No **Santuário de Maera**, separa os três lobisomens das duas bruxas. Contra Maera do Breu +3, sai da área das raízes antes do impacto. Os espinhos causam mais dano se estiveres amaldiçoado. Derrota os seis guardiões para abrir o baú atrás do altar.

### Missões dos NPCs

Procura um **! dourado** e aproxima-te até 7 m. Prime **J** para ver as ofertas e **Enter** para aceitar. Longe de um NPC, **J** abre as missões em curso. **Tab** alterna entre as duas listas. Usa **T** ou a estrela em cada missão para acompanhar várias ao mesmo tempo. O ecrã mostra as três últimas que marcaste. O mapa **M** reúne os destinos assinalados.

Há **122 tipos de missão** a solo e em COOP clássico. As propostas mudam a cada 30 minutos de tempo ativo. Podes aceitar missões para locais por descobrir. Segue as pistas pela ordem indicada e regressa a um NPC de missões para receber o prémio. Em COOP clássico, usa **Partilhar** para convidar jogadores próximos. Cada um começa o seu percurso e recebe o seu prémio.

### Masmorras, guardiões e contratos

| Local | Encontro |
|---|---|
| Esconderijo dos Corvos | Capitão dos Corvos e o seu bando |
| Templo dos Magos | Arquimago e cinco magos do templo |
| Templo Profanado | Hierofante Profanado e celebrantes |
| Cripta Esquecida | Rei Sepulto, Vigia de Cinza e Oráculo Ósseo na variante com cofre. O Rei Esquecido surge na variante antiga. |
| Ruínas dos Antigos | Guardiões das ruínas |
| Diário de contratos em cooperativo | Rei de Ossos. Abaixo de metade da vida, entra em fúria e chama lacaios. |

### Relíquias

Cada derrota elegível dá um único sorteio. As duas categorias são mutuamente exclusivas. Procura a relíquia no chão junto ao boss.

| Encontro | Exploração | Combate ★ | Total |
|---|---:|---:|---:|
| Capitão dos Corvos e outros guardiões elegíveis do bioma verde | 3,3% | 2% | 5,3% |
| Maera do Breu | 10% | 10% | 20% |
| Zarakh, Azrakh, Ymir e Rei do Inverno Eterno | 8% | 4,5% | 12,5% |
| Veyr e Vhalgor | 12% | 7,8% | 19,8% |
<!-- guide:end -->

## Expedições

Abre **F6** junto de um NPC de missões na cidade.

- **Palácio · rondas 1 a 100** — Enfrenta um boss a cada cinco rondas. Podes extrair depois de cada vitória. Da ronda 10 à 90, a cada dez rondas podes proteger metade da XP e do cobre do bloco ou apostar num bónus de 25% no próximo boss principal.
- **Arena dos Titãs · rondas 101 a 110** — Depois da ronda 100, escolhe continuar em F6. Cada ronda sorteia um boss com aura vermelha de +1 a +4. O sorteio inclui criaturas nativas e combatentes das estruturas e dos contratos. Nas rondas 101 a 105 recebes equipamento dourado. Da 106 à 110 recebes uma relíquia por vitória. Extrai para guardar os prémios.
- **Treino** — Escreve `/titas` a solo ou como anfitrião do cooperativo clássico. Começas na ronda 101 e usas F6 para continuar ou regressar. O treino não dá prémios.

## Histórico

Consulta [todas as versões e notas de lançamento](https://github.com/xTestMeX/cube-world-mod-releases/releases) ou o [guia anterior com o histórico até à .224](https://github.com/xTestMeX/cube-world-mod-releases/blob/362255633417c36724682da9e62e66cde26db685/README.md).
