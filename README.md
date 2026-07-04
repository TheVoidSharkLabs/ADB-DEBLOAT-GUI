<div align="center">

# ADB Debloat Panel

**Remova bloatwares, gerencie aplicativos e faça backups do seu Android — tudo de uma única interface.**

Uma ferramenta desktop construída com [Tauri](https://tauri.app/) + Rust que permite controle total sobre os aplicativos do seu dispositivo Android via ADB, sem precisar instalar nada no computador além do próprio programa.

![Windows](https://img.shields.io/badge/Plataforma-Windows%2010%2B-blue?style=flat-square)
![Tauri](https://img.shields.io/badge/Tauri-v2-FFC131?style=flat-square&logo=tauri)
![Rust](https://img.shields.io/badge/Rust-1.77%2B-orange?style=flat-square&logo=rust)
![License](https://img.shields.io/badge/Licença-MIT-green?style=flat-square)

</div>

---

## Recursos

### Gerenciamento de aplicativos

| Recurso | Descrição |
|---|---|
| Detecção automática | Reconhece o dispositivo conectado via USB sem configuração manual |
| Debloat por categorias | Pacotes organizados em **Samsung**, **Google**, **Knox**, **Facebook**, **Microsoft** e **Outros** |
| Listagem completa | Exibe aplicativos do sistema (`-s`) e do usuário (`-3`) com indicação visual |
| Busca instantânea | Filtragem em tempo real por nome do pacote |
| Ícones reais | Extrai os ícones diretamente do APK instalado no dispositivo, com cache local |

### Ações em lote

| Ação | Comando ADB equivalente |
|---|---|
| Desabilitar | `pm disable-user --user 0` |
| Reabilitar | `pm enable` |
| Forçar parada | `am force-stop` |
| Desinstalar (usuário) | `pm uninstall --user 0` |

### Backup de APKs

- Exporta **APKs simples** (pacote único) ou **XAPK** (split APKs) para a pasta de Downloads
- Acesso rápido à pasta de backups pelo botão integrado
- Nomes sanitizados para evitar conflitos de sistema de arquivos

### Navegação Android

- Alterna entre os modos de navegação do Android (gestos / botões) diretamente pela interface
- Leitura e gravação via `settings put/get secure navigation_mode`

### Extras

- **ADB integrado** — não é necessário instalar o ADB separadamente
- **Icon Server** — aplicativo Android auxiliar instalado automaticamente no dispositivo para extração de ícones via `PackageManager` (resolve ícones de apps com recursos ofuscados pelo R8/ProGuard)
- **Cache persistente** — ícones extraídos ficam salvos localmente e não precisam ser re-extraídos
- **Progresso em tempo real** — cada operação emite eventos de progresso com contagem, pacote atual e taxa de sucesso
- **Log detalhado** — registro de todos os comandos ADB executados com status (início / sucesso / falha)

---

## Arquitetura
