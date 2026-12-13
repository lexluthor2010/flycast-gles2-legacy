# Flycast 2.7 com OpenGL ES 2.0 em Hardware Antigo

**Português | English**

---

# 🇧🇷 Português

## 1. Sobre o projeto

Este projeto documenta a compilação, instalação e execução do emulador [Flycast](https://github.com/flyinghead/flycast), versão 2.7, utilizando OpenGL ES 2.0 em um notebook antigo equipado com GPU Intel GMA 4500M.

O objetivo é demonstrar uma alternativa para computadores que possuem limitações na implementação tradicional do OpenGL, mas oferecem suporte a OpenGL ES 2.0.

**Importante:** este documento descreve um experimento realizado em hardware e software específicos. Os resultados podem variar conforme o computador, o driver gráfico e o sistema operacional.

## 2. Hardware utilizado

| Componente | Especificação |
|---|---|
| Notebook | Semp Toshiba STI IS 1412 |
| Placa-mãe | R40IIx Rev. 0.2 |
| Chipset físico | Intel GL40 |
| Processador | Intel Pentium Dual-Core T4300 |
| Frequência | 2,10 GHz |
| Núcleos / threads | 2 / 2 |
| Memória RAM | 4 GB |
| Armazenamento | SSD |
| GPU | Intel GMA 4500M |
| Sistema operacional | Mageia 10 x86_64 |
| Driver gráfico | Mesa / Crocus |

## 3. Recursos gráficos

Recursos observados no computador utilizado:

- OpenGL 2.1.
- OpenGL ES 2.0.
- GLSL 1.20.
- GLSL ES 1.0.16.
- Renderização direta com aceleração de hardware.

O objetivo foi utilizar o caminho de renderização GLES2 do Flycast, em vez de depender de recursos mais recentes do OpenGL tradicional.

## 4. Obtenção do código-fonte

Foi utilizada a versão 2.7 do Flycast:

```bash
mkdir -p ~/projetos
cd ~/projetos

git clone --branch v2.7 --depth 1 --recurse-submodules \
  https://github.com/flyinghead/flycast.git flycast-gles2

cd flycast-gles2
```

Verificação da versão:

```bash
git describe --tags --always
```

Saída esperada:

```text
v2.7
```

## 5. Configuração da compilação

Foi utilizada a seguinte configuração CMake:

```bash
cmake -S . -B build-gles2 \
  -DCMAKE_BUILD_TYPE=Release \
  -DUSE_GLES2=ON \
  -DUSE_OPENGL=ON \
  -DUSE_VULKAN=OFF \
  -DUSE_HOST_SDL=ON
```

Principais opções:

- `USE_GLES2=ON`: habilita o caminho de renderização OpenGL ES 2.0.
- `USE_OPENGL=ON`: habilita o suporte ao renderizador OpenGL.
- `USE_VULKAN=OFF`: desabilita Vulkan.
- `USE_HOST_SDL=ON`: utiliza SDL como plataforma de execução.

## 6. Compilação

Como o computador possui 4 GB de RAM, a compilação foi realizada utilizando dois processos paralelos:

```bash
cmake --build build-gles2 --target flycast -j2
```

A compilação foi concluída com sucesso.

## 7. Problema específico com librhash

Durante os testes de configuração, foi identificado um problema de compatibilidade de instruções do processador com uma versão do pacote `lib64rhash1` do Mageia.

A versão anterior utilizava instruções SSE4.1, que não são suportadas pelo Pentium Dual-Core T4300.

A solução encontrada nesse ambiente foi instalar a revisão corrigida do pacote:

```text
lib64rhash1-1.4.6-2.mga10
```

Essa revisão desabilitou as extensões SSE problemáticas.

**Observação:** essa solução é específica do ambiente Mageia testado e não representa uma dependência universal do Flycast.

## 8. Execução e verificação do renderizador

Após a compilação:

```bash
./build-gles2/flycast
```

O programa iniciou corretamente e apresentou:

```text
OpenGL ES version 2.0
Vendor 'Intel'
Renderer 'Mesa Mobile Intel® GM45 Express Chipset (CTG)'
Version 'OpenGL ES 2.0 Mesa 26.2.8'
```

Essa saída confirma a criação de um contexto OpenGL ES 2.0 no equipamento testado.

A identificação apresentada pelo Mesa corresponde ao nome informado pelo renderizador gráfico. O chipset físico do notebook é Intel GL40.

## 9. Instalação nativa

A instalação foi realizada no diretório pessoal:

```bash
cmake --install build-gles2 --prefix "$HOME/.local"
```

Executável instalado:

```text
~/.local/bin/flycast
```

O processo também instalou o lançador do menu de aplicativos, ícones, arquivos de metadados e documentação.

## 10. Ajuste do tamanho da janela

O arquivo de configuração utilizado é:

```text
~/.config/flycast/emu.cfg
```

Configuração testada:

```ini
[window]
fullscreen = no
height = 480
left = 219
maximized = no
top = 282
width = 640
```

Essa configuração inicia o emulador em uma janela de 640 × 480 pixels.

A tecla F11 permite alternar entre janela e tela cheia.

## 11. Testes realizados

Foram testados 28 jogos de Dreamcast no equipamento descrito neste documento.

### Lista de jogos

1. 90 Minutes - Sega Championship Football (Europe) (EnFrDeEsIt)
2. Capcom vs. SNK - Millennium Fight 2000 (Japan) (Rev A)
3. Crazy Taxi (USA)
4. Crazy Taxi 2 (USA)
5. Dino Crisis (USA)
6. Dead or Alive 2 (USA)
7. F1 World Grand Prix (USA) (EnFrDeEs)
8. Fatal Fury - Mark of the Wolves (USA)
9. Fighting Force 2 (USA) (Rev A)
10. King of Fighters 2000 The (Japan)
11. King of Fighters 2001 The (Japan)
12. King of Fighters 2002 The (Japan) (EnJa)
13. King of Fighters The - Dream Match 1999 (USA) (EnJaEsPt)
14. King of Fighters The - Evolution (USA) (EnJaEsPt)
15. Legacy of Kain - Soul Reaver (USA)
16. Marvel vs. Capcom 2 - New Age of Heroes (Europe)
17. Marvel vs. Capcom - Clash of Super Heroes (USA)
18. Resident Evil 2 (USA)
19. Sega GT (USA)
20. Sega Rally 2
21. Sonic Adventure (USA)
22. Sonic Adventure 2 (USA)
23. Spider-Man (USA)
24. Street Fighter Alpha 3 (USA)
25. Tony Hawk's Pro Skater 2 (USA)
26. Tomb Raider Chronicles (USA)
27. UEFA Dream Soccer (Europe) (EnFrDeEs)
28. Vigilante 8 - 2nd Offense (USA)

### Resultados observados

- A interface gráfica iniciou corretamente.
- O renderizador OpenGL ES 2.0 foi inicializado.
- Não foram observadas distorções gráficas ou elementos visuais ausentes nos jogos testados.
- A maioria dos jogos apresentou funcionamento satisfatório.
- Vigilante 8 - 2nd Offense apresentou gráficos muito bons durante os testes.
- Alguns jogos apresentaram pequenas alterações na qualidade do áudio ou atraso na reprodução.
- Crazy Taxi, Dead or Alive 2 e Sega Rally 2 apresentaram desempenho mais lento.
- Nos demais jogos, o desempenho foi considerado satisfatório durante os testes realizados.

As limitações de desempenho podem estar relacionadas à capacidade do processador T4300, mas ainda seriam necessários testes específicos de utilização da CPU e de estabilidade da taxa de quadros para confirmar essa hipótese.

### Controle

Foi utilizado um adaptador USB Dual PSX, reconhecido pelo sistema como:

```text
ShanWan Twin USB Joystick
```

O controle foi reconhecido pelo SDL e funcionou nos jogos testados.

Entretanto, foi necessário realizar uma configuração manual adicional:

- Os comandos L e R do controle de Dreamcast precisaram ser associados manualmente aos botões L1 e R1 do controle PlayStation.
- A configuração automática do controle não associou esses dois botões.
- Alguns jogos exigem o uso do analógico, mas o funcionamento dos direcionais analógicos do adaptador não foi consistente em todos os testes.

Portanto, o reconhecimento do controle pelo sistema não garante que todos os botões e eixos estejam configurados automaticamente no emulador.

### BIOS e inicialização

O jogo Marvel vs. Capcom 2 foi iniciado utilizando REIOS, sem necessidade de uma BIOS externa.

Mensagem observada:

```text
Did not load BIOS, using reios
REIOS: Booting up
```

### Limitações dos testes

Os resultados apresentados correspondem ao equipamento e aos jogos testados. Não representam uma garantia de compatibilidade com toda a biblioteca de Dreamcast, Naomi ou Atomiswave.

Também não foram realizados benchmarks sistemáticos de desempenho.


## 12. Testes adicionais e suporte MIL-CD

Além dos 28 jogos relacionados anteriormente, foram realizados testes
adicionais com títulos de Dreamcast e Atomiswave utilizando imagens CHD.

### Jogos adicionais testados

| Jogo | Plataforma | Resultado |
|---|---|---|
| Breakers (USA Japan) (Unl) | Dreamcast — MIL-CD | Funcionamento confirmado em CHD |
| Metal Slug 6 | Atomiswave | Funcionamento confirmado em CHD |
| The King of Fighters Neowave | Atomiswave | Funcionamento confirmado em CHD |
| Capcom vs. SNK 2 | Dreamcast | Funcionamento confirmado em CHD convertido de GDI |

### Correção de leitura de CHDs MIL-CD

Durante os testes, foi identificado um problema no carregamento de
determinados arquivos CHD de jogos MIL-CD.

O arquivo CHD de *Breakers (USA Japan) (Unl)* passava pela verificação
do `chdman`, mas não era carregado corretamente pelo Flycast v2.7.
O carregamento apresentava uma mensagem relacionada a subtipo ou
pré/pós-intervalo não suportado.

A correção foi baseada na implementação oficial do Flycast:

- Commit original: [0abac3465dc9547dca5f30f3352fee10b67e34b2](https://github.com/flyinghead/flycast/commit/0abac3465dc9547dca5f30f3352fee10b67e34b2).
- Arquivos envolvidos: `core/imgread/chd.cpp` e `core/imgread/cue.cpp`.
- Alterações relacionadas ao tratamento de pregaps, sessões MIL-CD,
  troca de bytes de áudio e contabilização dos intervalos entre sessões.

A alteração foi aplicada à base Flycast v2.7, preservando a configuração
de compilação OpenGL ES 2.0 utilizada neste projeto.

O patch disponibilizado neste repositório contém somente as alterações
nesses dois arquivos. Não inclui arquivos de compilação nem o código
completo do Flycast.

### Aplicação do patch

Com o código-fonte oficial do Flycast v2.7 já obtido, execute na raiz
do repositório do Flycast. Ajuste o caminho de PATCH para a localização do arquivo baixado:

```bash
PATCH="/caminho/para/flycast-gles2-legacy/patches/flycast-v2.7-mil-cd-pregaps.patch"

git apply --check "$PATCH"
git apply "$PATCH"
```

O patch também pode ser consultado diretamente em:

`patches/flycast-v2.7-mil-cd-pregaps.patch`

### Resultado da validação

Após aplicar a correção:

- O Flycast foi recompilado com sucesso.
- A configuração OpenGL ES 2.0 foi mantida.
- O executável recompilado foi instalado e verificado.
- *Breakers (USA Japan) (Unl)* passou a carregar e funcionar normalmente
  a partir do CHD.
- A aplicação do patch foi verificada em uma cópia limpa da versão v2.7,
  sem conflitos.

Este teste confirma o funcionamento do caso MIL-CD utilizado na
validação. Não representa uma garantia de compatibilidade com todos
os jogos MIL-CD existentes.

### Capturas de tela

As imagens abaixo registram a interface e alguns dos jogos utilizados
nos testes deste projeto.

![Seleção de jogos do Flycast](images/flycast-game-list.png)

*Interface do Flycast e seleção de jogos.*

![Breakers MIL-CD](images/breakers-mil-cd.png)

*Breakers (USA Japan) (Unl), utilizado para validar a correção MIL-CD.*

![Metal Slug 6](images/metal-slug-6.png)

*Metal Slug 6 — Atomiswave.*

![The King of Fighters Neowave](images/kof-neowave.png)

*The King of Fighters Neowave — Atomiswave.*

![Capcom vs. SNK 2](images/capcom-vs-snk2.png)

*Capcom vs. SNK 2 — Dreamcast.*


## 13. Conclusão

Foi possível compilar, instalar e executar o Flycast 2.7 nativamente no Mageia 10, utilizando OpenGL ES 2.0 em um computador cuja implementação tradicional de OpenGL é limitada à versão 2.1.

Os testes demonstraram que o caminho GLES2 permite executar jogos de Dreamcast nesse hardware antigo, com resultados satisfatórios em boa parte dos títulos avaliados.

As principais limitações observadas estão relacionadas ao desempenho em alguns jogos, ao áudio em determinadas situações e à configuração dos controles analógicos.

O resultado demonstra que vale a pena investigar caminhos alternativos de renderização antes de descartar computadores antigos devido às limitações de versões do OpenGL.

## Créditos

- [Flycast](https://github.com/flyinghead/flycast)
- [Mageia Linux](https://www.mageia.org/)
- [Mesa 3D](https://mesa3d.org/)

---

# 🇬🇧 English

## 1. About this project

This project documents the compilation, installation, and execution of [Flycast](https://github.com/flyinghead/flycast), version 2.7, using OpenGL ES 2.0 on an older laptop equipped with an Intel GMA 4500M GPU.

The goal is to demonstrate an alternative for computers with limitations in their traditional OpenGL implementation but with OpenGL ES 2.0 support.

**Important:** this document describes an experiment performed on specific hardware and software. Results may vary depending on the computer, graphics driver, and operating system.

## 2. Test hardware

| Component | Specification |
|---|---|
| Laptop | Semp Toshiba STI IS 1412 |
| Motherboard | R40IIx Rev. 0.2 |
| Physical chipset | Intel GL40 |
| Processor | Intel Pentium Dual-Core T4300 |
| Frequency | 2.10 GHz |
| Cores / threads | 2 / 2 |
| RAM | 4 GB |
| Storage | SSD |
| GPU | Intel GMA 4500M |
| Operating system | Mageia 10 x86_64 |
| Graphics driver | Mesa / Crocus |

## 3. Graphics capabilities

Capabilities observed on the test computer:

- OpenGL 2.1.
- OpenGL ES 2.0.
- GLSL 1.20.
- GLSL ES 1.0.16.
- Direct rendering with hardware acceleration.

The goal was to use Flycast's GLES2 rendering path instead of relying on newer features of traditional OpenGL.

## 4. Getting the source code

The Flycast 2.7 release was used:

```bash
mkdir -p ~/projetos
cd ~/projetos

git clone --branch v2.7 --depth 1 --recurse-submodules \
  https://github.com/flyinghead/flycast.git flycast-gles2

cd flycast-gles2
```

Verify the version:

```bash
git describe --tags --always
```

Expected output:

```text
v2.7
```

## 5. Build configuration

The following CMake configuration was used:

```bash
cmake -S . -B build-gles2 \
  -DCMAKE_BUILD_TYPE=Release \
  -DUSE_GLES2=ON \
  -DUSE_OPENGL=ON \
  -DUSE_VULKAN=OFF \
  -DUSE_HOST_SDL=ON
```

Main options:

- `USE_GLES2=ON`: enables the OpenGL ES 2.0 rendering path.
- `USE_OPENGL=ON`: enables OpenGL renderer support.
- `USE_VULKAN=OFF`: disables Vulkan.
- `USE_HOST_SDL=ON`: uses SDL as the host platform.

## 6. Compilation

Since the computer has 4 GB of RAM, compilation was performed using two parallel jobs:

```bash
cmake --build build-gles2 --target flycast -j2
```

Compilation completed successfully.

## 7. A specific librhash issue

During configuration tests, a CPU instruction compatibility issue was identified with a version of the Mageia `lib64rhash1` package.

The previous package version used SSE4.1 instructions, which are not supported by the Pentium Dual-Core T4300.

The solution found in this environment was to install the corrected package revision:

```text
lib64rhash1-1.4.6-2.mga10
```

This revision disabled the problematic SSE extensions.

**Note:** this solution is specific to the tested Mageia environment and is not a universal Flycast dependency.

## 8. Running Flycast and checking the renderer

After compilation:

```bash
./build-gles2/flycast
```

The application started successfully and reported:

```text
OpenGL ES version 2.0
Vendor 'Intel'
Renderer 'Mesa Mobile Intel® GM45 Express Chipset (CTG)'
Version 'OpenGL ES 2.0 Mesa 26.2.8'
```

This output confirms that an OpenGL ES 2.0 context was successfully created on the test computer.

The Mesa renderer identification is the reported graphics renderer; the laptop's physical chipset is Intel GL40.

## 9. Native installation

The application was installed in the user's home directory:

```bash
cmake --install build-gles2 --prefix "$HOME/.local"
```

Installed executable:

```text
~/.local/bin/flycast
```

The installation also provided the desktop launcher, icons, metadata, and documentation files.

## 10. Window size configuration

The configuration file is:

```text
~/.config/flycast/emu.cfg
```

Tested configuration:

```ini
[window]
fullscreen = no
height = 480
left = 219
maximized = no
top = 282
width = 640
```

This configuration starts the emulator in a 640 × 480 pixel window.

F11 switches between windowed and fullscreen modes.

## 11. Tests performed

A total of 28 Dreamcast games were tested on the hardware described in this document.

### Game list

1. 90 Minutes - Sega Championship Football (Europe) (EnFrDeEsIt)
2. Capcom vs. SNK - Millennium Fight 2000 (Japan) (Rev A)
3. Crazy Taxi (USA)
4. Crazy Taxi 2 (USA)
5. Dino Crisis (USA)
6. Dead or Alive 2 (USA)
7. F1 World Grand Prix (USA) (EnFrDeEs)
8. Fatal Fury - Mark of the Wolves (USA)
9. Fighting Force 2 (USA) (Rev A)
10. King of Fighters 2000 The (Japan)
11. King of Fighters 2001 The (Japan)
12. King of Fighters 2002 The (Japan) (EnJa)
13. King of Fighters The - Dream Match 1999 (USA) (EnJaEsPt)
14. King of Fighters The - Evolution (USA) (EnJaEsPt)
15. Legacy of Kain - Soul Reaver (USA)
16. Marvel vs. Capcom 2 - New Age of Heroes (Europe)
17. Marvel vs. Capcom - Clash of Super Heroes (USA)
18. Resident Evil 2 (USA)
19. Sega GT (USA)
20. Sega Rally 2
21. Sonic Adventure (USA)
22. Sonic Adventure 2 (USA)
23. Spider-Man (USA)
24. Street Fighter Alpha 3 (USA)
25. Tony Hawk's Pro Skater 2 (USA)
26. Tomb Raider Chronicles (USA)
27. UEFA Dream Soccer (Europe) (EnFrDeEs)
28. Vigilante 8 - 2nd Offense (USA)

### Observed results

- The graphical interface started correctly.
- The OpenGL ES 2.0 renderer initialized successfully.
- No graphical distortions or missing visual elements were observed in the tested games.
- Most games performed satisfactorily.
- Vigilante 8 - 2nd Offense displayed very good graphics during testing.
- Some games showed minor audio quality issues or playback delays.
- Crazy Taxi, Dead or Alive 2, and Sega Rally 2 showed slower performance.
- Performance was considered satisfactory in the other tested games.

The performance limitations may be related to the processing power of the T4300 CPU. However, specific CPU usage and frame-rate measurements would be needed to confirm this hypothesis.

### Controller

A USB Dual PSX adapter was used and recognized by the system as:

```text
ShanWan Twin USB Joystick
```

The controller was recognized by SDL and worked in the tested games.

However, an additional manual configuration was necessary:

- The Dreamcast L and R controls had to be manually mapped to the PlayStation controller's L1 and R1 buttons.
- The automatic controller configuration did not assign these two buttons.
- Some games require analog input, but the adapter's analog sticks did not work consistently in every test.

Therefore, system-level controller recognition does not guarantee that every button and axis will be automatically configured in the emulator.

### BIOS and startup

Marvel vs. Capcom 2 was started using REIOS, without an external BIOS.

Observed messages:

```text
Did not load BIOS, using reios
REIOS: Booting up
```

### Testing limitations

These results apply to the specific hardware and games tested. They do not guarantee compatibility with the entire Dreamcast, Naomi, or Atomiswave libraries.

No systematic performance benchmarks were performed.


## 12. Additional testing and MIL-CD support

In addition to the 28 games listed previously, further tests were
performed with Dreamcast and Atomiswave titles using CHD images.

### Additional tested games

| Game | Platform | Result |
|---|---|---|
| Breakers (USA Japan) (Unl) | Dreamcast — MIL-CD | Successfully tested in CHD format |
| Metal Slug 6 | Atomiswave | Successfully tested in CHD format |
| The King of Fighters Neowave | Atomiswave | Successfully tested in CHD format |
| Capcom vs. SNK 2 | Dreamcast | Successfully tested in CHD converted from GDI |

### MIL-CD CHD loading fix

During testing, a loading problem was identified with certain
MIL-CD game images stored in CHD format.

The CHD image of *Breakers (USA Japan) (Unl)* passed `chdman`
verification but could not be loaded correctly by Flycast v2.7.
The emulator displayed an error related to unsupported subtype
or pre/post-gap data.

The fix was based on the official Flycast implementation:

- Original commit: [0abac3465dc9547dca5f30f3352fee10b67e34b2](https://github.com/flyinghead/flycast/commit/0abac3465dc9547dca5f30f3352fee10b67e34b2).
- Modified files: `core/imgread/chd.cpp` and `core/imgread/cue.cpp`.
- Changes address pregap handling, MIL-CD sessions, audio byte swapping,
  and gap accounting between sessions.

The change was applied to the Flycast v2.7 source base while preserving
the OpenGL ES 2.0 build configuration used in this project.

The patch provided in this repository contains only the changes to
those two source files. It does not include build files or the complete
Flycast source code.

### Applying the patch

After obtaining the official Flycast v2.7 source code, run the
following commands from the Flycast repository root. Adjust PATCH to the location of the downloaded file:

```bash
PATCH="/caminho/para/flycast-gles2-legacy/patches/flycast-v2.7-mil-cd-pregaps.patch"

git apply --check "$PATCH"
git apply "$PATCH"
```

The patch is also available at:

`patches/flycast-v2.7-mil-cd-pregaps.patch`

### Validation results

After applying the fix:

- Flycast was successfully rebuilt.
- The OpenGL ES 2.0 configuration was preserved.
- The rebuilt executable was installed and verified.
- *Breakers (USA Japan) (Unl)* loaded and ran successfully from CHD.
- Patch application was checked against a clean v2.7 source tree
  without conflicts.

This test confirms the MIL-CD case used for validation. It does not
guarantee compatibility with every existing MIL-CD game.

### Screenshots

The following images document the emulator interface and some of the
games tested in this project.

![Flycast game selection](images/flycast-game-list.png)

*Flycast interface and game selection.*

![Breakers MIL-CD](images/breakers-mil-cd.png)

*Breakers (USA Japan) (Unl), used to validate the MIL-CD fix.*

![Metal Slug 6](images/metal-slug-6.png)

*Metal Slug 6 — Atomiswave.*

![The King of Fighters Neowave](images/kof-neowave.png)

*The King of Fighters Neowave — Atomiswave.*

![Capcom vs. SNK 2](images/capcom-vs-snk2.png)

*Capcom vs. SNK 2 — Dreamcast.*


## 13. Conclusion

Flycast 2.7 was successfully compiled, installed, and executed natively on Mageia 10 using OpenGL ES 2.0 on a computer whose traditional OpenGL implementation is limited to version 2.1.

The tests demonstrated that the GLES2 rendering path makes it possible to run Dreamcast games on this older hardware, with satisfactory results in most of the tested titles.

The main limitations observed were performance in some games, occasional audio issues, and controller analog-input configuration.

This result demonstrates why alternative rendering paths are worth investigating before considering older computers unusable due to OpenGL version limitations.

## Credits

- [Flycast](https://github.com/flyinghead/flycast)
- [Mageia Linux](https://www.mageia.org/)
- [Mesa 3D](https://mesa3d.org/)

---

**Tested hardware:** Semp Toshiba STI IS 1412 / Intel GMA 4500M / Pentium Dual-Core T4300.
