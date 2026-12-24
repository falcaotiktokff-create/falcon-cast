<p align="center">
  <img src="assets/falcon-cast-banner.png" alt="Falcon Cast — Universal Zero-Delay Mirror & Keymapper PRO" width="100%" />
</p>

<h1 align="center">🦅 Falcon Cast</h1>

<p align="center">
  <strong>Espelhamento de Tela Android → PC com Latência Zero, Qualidade Máxima, OTG UHID e Keymapper PRO</strong><br/>
  Compatível com <strong>todos os celulares Android</strong> (Samsung, Xiaomi/Redmi/POCO, Motorola, Realme, ASUS, Google Pixel, etc.) e <strong>todas as placas de vídeo</strong> (<strong>NVIDIA</strong>, <strong>AMD Radeon</strong> e <strong>Intel</strong>).
</p>

---

## 🚀 Principais Recursos

- **⚡ Motor Nativo Direct3D 11 (`ALLOW_TEARING` + Zero-Copy D3D11VA):** Decodificação por hardware nativa em **NVIDIA (NVDEC)**, **AMD Radeon (VCN/UVD)** e **Intel (QuickSync)**, sem cópia de memória para a CPU e com apresentação imediata na tela.
- **🖥️ Resolução Automática do Monitor:** O Falcon Cast detecta automaticamente a resolução física real do monitor do seu PC (ex: `1920×1080`, `2560×1440`, `1440×900`, `1366×768`) e ajusta a tela do celular automaticamente — com opções **Sem Modo DeX** (tela principal) ou **Display Virtual**.
- **🎮 Keymapper Nativo PRO (Teclado & Mouse + Controle/Gamepad):**
  - Editor visual ao vivo em cima do jogo (`F8`) com editores dedicados para **Analógico WASD**, **Botão de Atirar (Fire)**, **Swipe**, **Macros** e **Mira**.
  - Sensibilidade X/Y independente, sensibilidade ADS, curva de mira, polling rate ajustável (`100 Hz` até `1000 Hz`), anti-wobble e troca rápida de perfis de HUD.
  - Aba dedicada para **Controle / Gamepad (XInput)** com rebind real de botões, deadzone, curva de mira e vibração.
  - Importação e exportação de perfis compatível com **Panda Mouse Pro** e **GG Mouse Pro**.
- **🔌 OTG via UHID (0ms) + Modo Só USB HUD (Sem Vídeo):** Emulação direta de mouse/teclado físico no kernel do Android (`/dev/uhid`) ou modo **Só USB HUD** para jogar olhando direto na tela do celular sem gastar banda com vídeo.
- **📡 Direct Wi-Fi PRO:** Conexão sem fio direta TCP (`TCP_NODELAY` + DSCP EF) sem passar pelo túnel lento do ADB.
- **🎬 Modo Filme (100 Mbps + Áudio PCM 48kHz):** Máxima qualidade visual com VSync ativado (zero tearing) e áudio estéreo direto no PC.
- **🔥 Game Boost Universal:** Detecta automaticamente a taxa de atualização máxima do seu celular (`60 / 90 / 120 / 144 Hz`), trava no máximo e desativa animações do sistema durante a sessão (restaurando tudo ao fechar).
- **📼 Extras PRO:** Replay Instantâneo em RAM (`F6`), Mini-HUD de telemetria (FPS / bateria / temperatura), alerta térmico, botões rápidos do Android (Voltar, Home, Recentes, Volume, Notificações) e sincronização de área de transferência (`Ctrl+V`).

---

## 📥 Como Instalar e Usar

### 1. Prepare o seu celular Android (apenas 1 vez)
1. Abra **Configurações → Sobre o telefone → Informações do software**.
2. Toque **7 vezes** em **Número de compilação** até ativar o **Modo Desenvolvedor**.
3. Volte em **Opções do desenvolvedor** e ative **Depuração USB**.
4. *(Opcional — Xiaomi/POCO/Redmi)* Ative também **Depuração USB (Configurações de segurança)** para permitir controle de toque/teclado.

### 2. Baixe e execute o Falcon Cast no PC
1. Baixe este repositório (botão verde **Code → Download ZIP**) e extraia a pasta completa.
2. Conecte o celular no PC com um cabo USB de boa qualidade e aceite a janela **"Permitir depuração USB"** no celular.
3. Abra o **`FalconCast.exe`**.
   > ⚠️ **Importante:** Mantenha a pasta `runtime/` e a pasta `assets/` sempre junto com o `FalconCast.exe`.

### 3. Escolha seu perfil e clique em Iniciar
*(O Keymapper Nativo vem desativado em todos os perfis, exceto no perfil **Para Jogos (Keymapper)**.)*
- **⚡ Para Jogos:** Máxima qualidade sem perder nitidez e zero delay (Keymapper desativado).
- **🎮 Para Jogos (Keymapper):** Mesmo motor zero-delay com **Keymapper Nativo já ativado** pronto para jogar com teclado e mouse.
- **🎬 Para Filmes:** 100 Mbps + VSync + Áudio estéreo no PC + tela do celular apagada.
- **📡 Modo Wi-Fi (Beta):** Conecte 1 vez no cabo USB, clique em **Wi-Fi TCP/IP** para parear e jogue sem fio.
- **🔌 Só USB HUD (Sem Vídeo):** Usa seu mouse e teclado do PC direto no celular com zero atraso e sem transmitir vídeo.

---

## ⌨️ Atalhos Durante a Transmissão

| Atalho | Função |
| :--- | :--- |
| **`F1` / `F2` / `F3`** | Alterna modo de tela: **Fit (Original)** / **Zoom (Sem Bordas)** / **Ajuste (Esticado)** |
| **`F4`** | Liga/desliga nitidez GPU (CAS Sharpness) |
| **`F5`** | Mostra/oculta setinha do mouse no modo UHID |
| **`F6`** | Salva **Replay Instantâneo** (`.mp4` na pasta Vídeos) |
| **`F7`** | Esconde/mostra o HUD do mapeador |
| **`F8`** | Abre/fecha o **Editor Ao Vivo** do Keymapper em cima do jogo |
| **`F9` / `F10` / `F12`** | Ativa/desativa UHID (Tudo / Mouse / Teclado) |
| **`F11`** | Alterna Tela Cheia / Janela |
| **`Alt + O`** | Apaga ou acende a tela física do celular |
| **`Alt Esquerdo`** | Libera ou trava o cursor do mouse |

---

## 🖥️ Requisitos de Sistema

- **PC:** Windows 10 ou Windows 11 (64-bit) • GPU compatível com Direct3D 11 (**NVIDIA**, **AMD Radeon** ou **Intel**).
- **Celular:** Android 8.0 ou superior (qualquer marca e processador).
