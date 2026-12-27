# Maicon Nunes

### Desenvolvedor de Software • C#/.NET • TypeScript • React • Python

Desenvolvo aplicações voltadas a problemas reais: automação para Windows, ferramentas de assistência técnica, aplicações web, integrações com APIs e jogos com recursos de rede.

Minha experiência prática com tecnologia começou em manutenção e suporte de computadores. Hoje aplico esse conhecimento de campo no desenvolvimento de software, criando soluções que precisam funcionar fora do ambiente de estudo.

## Projetos em destaque

### [SLT Desktop Control Remote](https://github.com/mikerock12/slt-desktop-control-remote)
**C# · .NET 10 · WPF · Kotlin · Jetpack Compose · CameraX · ECDH P-256 · AES-256-GCM · Windows/Android**

Controle o seu PC Windows em tempo real pelo celular Android **na mesma rede local (LAN)**, sem nuvem. O executável Windows gera um QR Code (sem embutir a senha) e exige uma senha forte de 12 caracteres (maiúsculas, minúsculas, números e especiais). O app Android lê o QR Code, autentica com PBKDF2-HMAC-SHA256 + ECDH P-256 + AES-256-GCM anti-replay e oferece tela ao vivo com zoom pinça até 5x, modo tela cheia, mouse touch direto/trackpad e teclado virtual que abre automaticamente ao clicar em campos de digitação no PC. [Página oficial no portal SLT](https://softwares.smellsliketech.com.br/apps/desktop-control-remote/) · [Releases (.exe e .apk)](https://github.com/mikerock12/slt-desktop-control-remote/releases).

### [SLT Audio Hub](https://github.com/mikerock12/slt-audio-hub)
**Kotlin · Jetpack Compose · Media3 · Room · Rust/JNI · DSP · Android 12+**

Central de som multicaixas para Android com prioridade de bancada no POCO X7 Pro (HyperOS). Prioriza o compartilhamento simultâneo nativo (`OEM_SHARED`) em duas ou mais caixas Bluetooth, inclui player local SAF/Media3, calibração acústica guiada de 12 sinais por caixa (**SLT Sync** com correlação FFT e rejeição robusta MAD em Rust), atribuição de canais (**SLT Channel Studio**), automação espacial contínua (**SLT Motion Surround**) e receptor opcional autenticado na LAN (**SLT Receiver**).

Separa capacidade declarada pela API de capacidade comprovada por ensaio físico, sem exigir root nem prometer controle individual onde o transporte espelha um fluxo único. [Manual pt-BR](https://github.com/mikerock12/slt-audio-hub/blob/main/docs/MANUAL_PT_BR.md) · [Relatório de compatibilidade](https://github.com/mikerock12/slt-audio-hub/blob/main/docs/COMPATIBILITY_REPORT.md) · [Roteiro de bancada](https://github.com/mikerock12/slt-audio-hub/blob/main/docs/qa/BENCH_RUNBOOK_POCO_X7_PRO.md).

### [Tonal Hub — Tonalify & IndieTonal](https://github.com/mikerock12/tonal-hub)
**C++20 · Qt/QML · Java/JNI · Rust/librespot · SQLite · Windows/Android**

Hub musical com Spotify no Tonalify e fontes independentes no IndieTonal. Inclui playlists a partir de texto, favoritos, fila com Descoberta 2+1, letras com tradução pt-BR, estatísticas locais e efeitos de áudio. Derivado do Tonal de [Matheus Nunes (natheus)](https://github.com/natheus/tonal-player), com créditos e licença MIT preservados.

No benchmark histórico da versão 0.8, usou **77,33% menos RAM no Windows** durante a reprodução da mesma faixa; esse número se limita ao cenário medido. A comparação Android disponível é sem login, sem conclusão de vantagem em streaming. [Guia visual](https://github.com/mikerock12/tonal-hub/blob/main/docs/GUIA_VISUAL.md) · [Benchmarks e metodologia](https://github.com/mikerock12/tonal-hub/blob/main/docs/BENCHMARKS.md).

### [Text to Spotify Playlist](https://github.com/mikerock12/PlaylistSpotify)
**React · TypeScript · Spotify Web API · OAuth 2.0 PKCE**

Transforma listas e setlists em texto em playlists reais no Spotify. Possui parser próprio, detecção de artista, busca em cascata, ranking de correspondências, tratamento de ambiguidades e autenticação PKCE.

### [Otimizador Low Hardware](https://github.com/mikerock12/otimizador-low-hardware)
**C# · .NET Framework · WinForms · WMI · Win32/PInvoke**

Ferramenta para diagnóstico e otimização de computadores Windows de baixo desempenho. Detecta hardware, escolhe perfis de otimização e registra o estado anterior para permitir reversão.

### [Rua de Aço](https://github.com/mikerock12/RuaDeAco)
**TypeScript · Phaser · Cloudflare Workers · Durable Objects · WebSocket**

Jogo de luta 2D com multiplayer online. A simulação de combate é determinística e o modo online usa lockstep, salas privadas e verificação periódica de divergência de estado.

### [AutoInstall — Smells Like Tech](https://github.com/mikerock12/autoinstall-smells-like-tech)
**C# · Windows Update API · winget · Microsoft Store**

Automatiza o pós-formatação do Windows: atualizações, drivers, instalação de programas, reinicializações e retomada automática do processo.

### [SLT — Gestão de Gastos](https://github.com/mikerock12/slt-gestao-de-gastos)
**Python · tkinter · Three.js · GSAP · PyInstaller**

Transforma dados exportados do Nota Fiscal Gaúcha em um relatório navegável de consumo, com classificação de produtos, consolidação de dados e visualizações 3D.

### [Mike & Denyse: Nightfall](https://github.com/mikerock12/MikeAndDenyse-Nightfall)
**Unity · C# · Netcode for GameObjects · Android**

Platformer 2D cooperativo para Android com multiplayer local via Wi‑Fi, descoberta de sala por UDP e simulação host-authoritative.

## Tecnologias

`C#` `/.NET` `WinForms` `Kotlin` `Jetpack Compose` `Rust` `Android` `TypeScript` `JavaScript` `React` `Python` `Git` `GitHub` `SQLite` `REST APIs` `OAuth 2.0` `WebSocket` `Unity` `Phaser`

## Contato

- GitHub: [@mikerock12](https://github.com/mikerock12)
- Site: [smellsliketech.com.br](https://www.smellsliketech.com.br)

---

**Maicon Nunes**
