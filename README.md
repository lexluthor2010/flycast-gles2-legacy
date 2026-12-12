# Flycast 2.7 with OpenGL ES 2.0 on Legacy Hardware
# Flycast 2.7 com OpenGL ES 2.0 em Hardware Antigo

**Português | English**

---

# 🇬🇧 English

## 1. About this project

This project documents the compilation and execution of [Flycast](https://github.com/flyinghead/flycast), version 2.7, using OpenGL ES 2.0 on an older laptop equipped with an Intel GMA 4500M GPU.

The goal is to demonstrate an alternative for computers with limitations in their traditional OpenGL implementation but with OpenGL ES 2.0 support.

**Important:** This document describes an experiment and a procedure tested on specific hardware. Results may vary depending on the computer, graphics driver, and operating system.

## 2. Test hardware

| Component | Specification |
|---|---|
| Laptop | Semp Toshiba STI IS 1412 |
| Motherboard | R40IIx Rev. 0.2 |
| Chipset | Intel GL40 |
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

Marvel vs. Capcom 2 was used for testing.

Observed results:

- Graphical interface started successfully.
- OpenGL ES 2.0 renderer initialized.
- Game image displayed correctly.
- Audio working.
- USB controller recognized and working.
- Game started using REIOS, without an external BIOS.

Controller used: USB Dual PSX adapter, recognized by the system as ShanWan Twin USB Joystick.

**Testing limitation:** successful operation was confirmed with this game and this computer. Not all Dreamcast, Naomi, and Atomiswave games were tested.

## 12. Conclusion

Flycast 2.7 was successfully compiled, installed, and executed natively on Mageia 10 using OpenGL ES 2.0 on a computer whose traditional OpenGL implementation is limited to version 2.1.

This result demonstrates why alternative rendering paths are worth investigating before considering older computers unusable due to OpenGL version limitations.

## Credits

- [Flycast](https://github.com/flyinghead/flycast)
- [Mageia Linux](https://www.mageia.org/)
- [Mesa 3D](https://mesa3d.org/)

---

**Tested hardware:** Semp Toshiba STI IS 1412 / Intel GMA 4500M / Pentium Dual-Core T4300.

---

# 🇧🇷 Português

## 1. Sobre o projeto

Este projeto documenta a compilação e execução do emulador [Flycast](https://github.com/flyinghead/flycast), versão 2.7, utilizando OpenGL ES 2.0 em um notebook antigo com GPU Intel GMA 4500M.

O objetivo é demonstrar uma alternativa para computadores que possuem limitações na implementação tradicional do OpenGL, mas oferecem suporte a OpenGL ES 2.0.

**Importante:** este é um relato de experiência e um procedimento testado em hardware específico. Os resultados podem variar conforme o equipamento, o driver gráfico e o sistema operacional.

## 2. Hardware utilizado

| Componente | Especificação |
|---|---|
| Notebook | Semp Toshiba STI IS 1412 |
| Placa-mãe | R40IIx Rev. 0.2 |
| Chipset | Intel GL40 |
| Processador | Intel Pentium Dual-Core T4300 |
| Frequência | 2,10 GHz |
| Núcleos / threads | 2 / 2 |
| Memória RAM | 4 GB |
| Armazenamento | SSD |
| GPU | Intel GMA 4500M |
| Sistema operacional | Mageia 10 x86_64 |
| Driver gráfico | Mesa / Crocus |

## 3. Recursos gráficos

Características observadas no equipamento:

- OpenGL 2.1.
- OpenGL ES 2.0.
- GLSL 1.20.
- GLSL ES 1.0.16.
- Renderização direta e acelerada por hardware.

O objetivo foi utilizar o caminho de renderização GLES2 do Flycast, em vez de depender de recursos mais recentes do OpenGL tradicional.

## 4. Obtenção do código-fonte

Foi utilizada a versão 2.7 do projeto:

```bash
mkdir -p ~/projetos
cd ~/projetos

git clone --branch v2.7 --depth 1 --recurse-submodules \
  https://github.com/flyinghead/flycast.git flycast-gles2

cd flycast-gles2
```

Verifique a versão:

```bash
git describe --tags --always
```

Resultado esperado:

```text
v2.7
```

## 5. Configuração da compilação

A configuração utilizada no CMake foi:

```bash
cmake -S . -B build-gles2 \
  -DCMAKE_BUILD_TYPE=Release \
  -DUSE_GLES2=ON \
  -DUSE_OPENGL=ON \
  -DUSE_VULKAN=OFF \
  -DUSE_HOST_SDL=ON
```

Principais opções:

- `USE_GLES2=ON`: habilita o caminho OpenGL ES 2.0.
- `USE_OPENGL=ON`: habilita o suporte ao renderizador OpenGL.
- `USE_VULKAN=OFF`: desabilita Vulkan.
- `USE_HOST_SDL=ON`: utiliza SDL como plataforma de execução.

## 6. Compilação

Como o equipamento possui 4 GB de RAM, foi utilizada compilação com dois processos:

```bash
cmake --build build-gles2 --target flycast -j2
```

A compilação foi concluída com sucesso.

## 7. Problema específico com librhash

Durante os testes de configuração, foi identificado um problema de incompatibilidade de instruções de CPU com uma versão do pacote `lib64rhash1` do Mageia.

A versão anterior utilizava instruções SSE4.1, não suportadas pelo Pentium Dual-Core T4300.

A solução encontrada neste ambiente foi instalar a revisão corrigida:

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

A identificação apresentada pelo Mesa é a identificação do renderizador gráfico; o chipset físico informado para o notebook é Intel GL40.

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

Foi utilizado o jogo Marvel vs. Capcom 2.

Resultados observados:

- Interface gráfica iniciando corretamente.
- Renderizador OpenGL ES 2.0 inicializado.
- Imagem do jogo apresentada.
- Áudio funcionando.
- Controle USB reconhecido e funcionando.
- Jogo iniciado com REIOS, sem BIOS externa.

Controle utilizado: adaptador USB Dual PSX, reconhecido pelo sistema como ShanWan Twin USB Joystick.

**Limitação dos testes:** o funcionamento foi confirmado com esse jogo e equipamento. Não foram testados todos os jogos de Dreamcast, Naomi e Atomiswave.

## 12. Conclusão

Foi possível compilar, instalar e executar o Flycast 2.7 nativamente no Mageia 10, utilizando OpenGL ES 2.0 em um computador cuja implementação tradicional de OpenGL é limitada à versão 2.1.

O resultado demonstra que vale a pena investigar caminhos alternativos de renderização antes de descartar computadores antigos devido às limitações de versões do OpenGL.

## Créditos

- [Flycast](https://github.com/flyinghead/flycast)
- [Mageia Linux](https://www.mageia.org/)
- [Mesa 3D](https://mesa3d.org/)

  ---


**Documentation language:** Portuguese and English.
