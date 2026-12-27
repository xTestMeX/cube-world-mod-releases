# Cube World Mod

Joga **Cube World Alpha de 23/07/2013** a solo ou em cooperativo com 11 classes, masmorras no deserto e na neve e expedições de 110 rondas.

## Descarregar

<!-- preview:start -->
**Preview .278** · Mod `0.37.0-coop.preview.278` · Launcher `0.2.278`

[**Windows x64 (.exe)**](https://github.com/xTestMeX/cube-world-mod-releases/releases/download/0.37.0-coop.preview.278/CubeWorldMod-Windows-x64.exe) · [**Linux x64 (.AppImage)**](https://github.com/xTestMeX/cube-world-mod-releases/releases/download/0.37.0-coop.preview.278/CubeWorldMod-Linux-x64.AppImage)

[Notas e pacotes](https://github.com/xTestMeX/cube-world-mod-releases/releases/tag/0.37.0-coop.preview.278) · [SHA256SUMS](https://github.com/xTestMeX/cube-world-mod-releases/releases/download/0.37.0-coop.preview.278/SHA256SUMS) · [Código-fonte](https://github.com/xTestMeX/cube-world-mod-releases/releases/download/0.37.0-coop.preview.278/cube-world-0.37.0-coop.preview.278-sources.zip)
<!-- preview:end -->

[Instalação](#instalação) · [Classes e habilidades](#classes-e-habilidades) · [Arcanist](#arcanist) · [Bosses](#bosses) · [Expedições](#expedições) · [Histórico](#histórico)

## Instalação

1. Guarda uma cópia dos mundos e das personagens. Fecha o jogo e o servidor.
2. Descarrega o launcher para o teu sistema. Em Linux, dá permissão de execução ao AppImage nas propriedades do ficheiro.
3. Indica a pasta da tua instalação original. O launcher verifica os executáveis e prepara uma cópia isolada. Se já tens o launcher, escolhe **Procurar atualizações** e volta a abri-lo depois de atualizar.
4. Para jogar em grupo, confirma que o anfitrião e todos os convidados usam as mesmas versões do mod e do launcher. Inicia uma nova sessão depois da atualização.

**O cooperativo está em testes.** Cada jogador precisa da sua própria cópia compatível. Os pacotes excluem Cube.exe, Server.exe, bases de dados originais e gravações. O launcher é x64 e as DLLs do jogo são x86. O projeto Vulkan é separado.

## Classes e habilidades

Abre **X** para distribuir pontos. **M1** e **M2** são os botões esquerdo e direito do rato. As teclas **1 a 4** ativam as habilidades aprendidas. Nas classes originais, M1 e M2 dependem da arma.

### Guerreiro

Na **.278**, escolhe a especialização em X e confirma com **Learn**. A tecla 4 conserva os pontos investidos em Pulso Sísmico, que saiu da árvore. As duas opções partilham até 20 pontos e o mesmo temporizador. A recarga começa ao ativar.

| Especialização | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Guardian | Smash | Cyclone | Bulwark | Luta pela Sobrevivência |
| Berserker | Smash | Cyclone | War Frenzy | Dor Convertida |

**Guardian · Luta pela Sobrevivência** — Usa Smash e Cyclone antes de receberes golpes. Durante 6 s, cada ataque inimigo que te cause dano reduz as recargas em curso dessas duas habilidades. A redução perde-se se já estiverem prontas. Bulwark e a própria tecla 4 mantêm as recargas.

**Berserker · Dor Convertida** — Cada golpe que te cause dano durante 6 s acende um cristal. O quarto provoca uma única explosão de fogo num raio de **12 m** à tua volta. Com um a três golpes, a explosão ocorre no fim dos 6 s e causa dano proporcional. Sem golpes, não há explosão. A recarga base é de **14 s**.

| Nível | Guardian · recarga | Redução por golpe | Berserker · recarga | Dano por cristal | Explosão completa |
|---|---:|---:|---:|---:|---:|
| 1 | 11,52 s | 1,12 s | 13,44 s | 168% | 672% |
| 10 | 7,20 s | 2,20 s | 8,40 s | 330% | 1320% |
| 20 | 7,20 s | 3,40 s | 8,40 s | 510% | 2040% |

### Arqueiro, Mago e Ladino

| Classe | Especialização | Habilidades originais | Tecla 4 |
|---|---|---|---|
| Arqueiro | Scout | Kick, Retreat, Scout's Swiftness | **Rajada Implacável** dispara 7 flechas em 0,625 s. Acertos seguidos aumentam o dano de 55% até 125%. Uma falha reinicia a sequência. |
| Arqueiro | Sniper | Kick, Retreat, Aim | **Disparo do Carrasco** cria duas imagens. Após 2 s, as três flechas juntas causam 500% do ataque mais 5% da vida máxima do alvo, ou 2% contra bosses. Atordoa inimigos comuns durante 1,8 s. |
| Mago | Fire Mage | Mana Shield, Teleport, Fire Explosion | **Eco Arcano** faz o próximo acerto explodir à volta do alvo. |
| Mago | Water Mage | Mana Shield, Teleport, Healing Stream | **Eco Arcano** provoca a mesma explosão. |
| Ladino | Assassin e Ninja | Intercept, Sneak, Camouflage e Shuriken Attack, conforme a especialização | **Passo Sombrio** permite avançar e reforça os três acertos seguintes durante o efeito. |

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

<details>
<summary>Ver as habilidades dos cinco bosses da neve e do deserto</summary>

- **Zarakh** — Teia de Captura, Campo de Teias, Emboscada Subterrânea, Casulo da Morte, Guilhotina de Seda, Arpão Subterrâneo, Rotação Tecelã, Marioneta de Seda, Muda de Pele, Domínio da Tecelã.
- **Azrakh** — Lâminas de Areia, Sepultura de Areia, Mãos do Deserto, Tempestade de Areia, Estacas de Areia, Maré de Areia, Miragem, Caixão de Areia, Serpente de Areia, Ira do Faraó.
- **Rei do Inverno Eterno** — Sentença Partida, Lua de Vidro, Rompe-Muralhas, Dobre dos Sinos, Procissão das Brasas, Prisão Glacial, Execução Invernal, Fúria Eterna, Lâminas da Coroa.
- **Ymir** — Falha Gémea, Monólito Glacial, Mil Agulhas, Investida Titânica, Deriva Continental, Mão do Abismo, Marcha dos Cataclismos, Palmas da Extinção, Avalanche, Último Batimento.
- **Veyr** — Investida Fantasma, Serra Glacial, Garras da Extinção, Caçador da Nevasca, Espelhos do Inverno, Caçada Implacável, Espectro Polar, Ricochete de Cristal, Predador do Gelo, Zero Absoluto.

</details>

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
| Zarakh, Azrakh, Ymir e Rei do Inverno Eterno | 8% | 4,5% | 12,5% |
| Veyr | 12% | 7,8% | 19,8% |

## Expedições

Abre **F6** junto de um NPC de missões na cidade.

- **Palácio · rondas 1 a 100** — Enfrenta um boss a cada cinco rondas. Podes extrair depois de cada vitória. Da ronda 10 à 90, a cada dez rondas podes proteger metade da XP e do cobre do bloco ou apostar num bónus de 25% no próximo boss principal.
- **Arena dos Titãs · rondas 101 a 110** — Depois da ronda 100, escolhe continuar em F6. Cada ronda sorteia um boss com aura vermelha de +1 a +4. O sorteio inclui criaturas nativas e combatentes das estruturas e dos contratos. Nas rondas 101 a 105 recebes equipamento dourado. Da 106 à 110 recebes uma relíquia por vitória. Extrai para guardar os prémios.
- **Treino** — Escreve `/titas` a solo ou como anfitrião do cooperativo clássico. Começas na ronda 101 e usas F6 para continuar ou regressar. O treino não dá prémios.

## Histórico

Consulta [todas as versões e notas de lançamento](https://github.com/xTestMeX/cube-world-mod-releases/releases) ou o [guia anterior com o histórico até à .224](https://github.com/xTestMeX/cube-world-mod-releases/blob/362255633417c36724682da9e62e66cde26db685/README.md).
