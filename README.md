# 🚦 RotaLivre — Mobilidade Urbana Inclusiva e Acessível em Sergipe

<div align="center">

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose%20%2F%20Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![MinSDK](https://img.shields.io/badge/MinSDK-24%2B-blue?style=for-the-badge)](https://developer.android.com)
[![Offline First](https://img.shields.io/badge/Architecture-Offline--First%20%2F%20Room-success?style=for-the-badge)](https://developer.android.com/training/data-storage/room)
[![OpenStreetMap](https://img.shields.io/badge/Maps-OSMDroid%20(Sem%20Chave)-orange?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org)

**Um aplicativo Android nativo de mapa interativo e navegação colaborativa com foco em autonomia para Pessoas com Deficiência (PCD), alertas comunitários em tempo real e cobertura especializada de Sergipe.**

[📥 Baixar APK Oficial v1.0](https://github.com/nsaatanazio-tech/RotaLivre/releases/download/v1.0/RotaLivre.apk) • [📖 Release Notes](https://github.com/nsaatanazio-tech/RotaLivre/releases/tag/v1.0)

</div>

---

## 🎯 Visão Geral do Projeto

O **RotaLivre** combina a dinâmica de alertas em tempo real (no estilo Waze) com uma camada avançada de **acessibilidade urbana**, oferecendo roteamento inteligente, verificação colaborativa de rotas e pontos de interesse com foco inicial no estado de **Sergipe** — cobrindo detalhadamente o **Centro de Aracaju**, **Estância** e cidades polo como **São Cristóvão**, **Itabaiana** e **Lagarto**.

---

## ♿ Perfis de Navegação e Acessibilidade

O usuário escolhe seu perfil na tela inicial ou alterna a qualquer momento com apenas um toque:

- ♿ **Cadeirante / Mobilidade Reduzida**: Avalia rampas de acesso, elevadores, banheiros adaptados, vagas reservadas, circulação ampla e balcões rebaixados. Roteamento exclusivo até as coordenadas da **entrada acessível** (independente da entrada geral).
- 👁️ **Pessoa Cega / Baixa Visão**: Avalia piso tátil, cardápios em Braille, permissão para cão-guia e micro-navegação descritiva. Conta com **suporte completo a TalkBack / TTS**, **bússola falada** (em posições de relógio) e **vibração háptica direcional**.
- 🧏 **Pessoa Surda / Deficiência Auditiva**: Avalia atendimento em Libras e sinalização visual. Inclui o **Cartão de Comunicação Visual** em tela cheia (com frases prontas, leitura em voz alta e Modo Sol de alto brilho).
- 🌐 **Universal (Mapa Normal)**: Exibe todos os locais e sinaliza visualmente locais sem acessibilidade com marcador vermelho (✕).

### Recursos de Conforto e Inclusão
- **Modo Alto Contraste** e **Modo Escuro Urbano** adaptados para legibilidade sob sol forte.
- **Escala de Fonte Dinâmica** (1.0x a 1.5x) sem quebras de layout.
- **Modo Calmo**: Traça trajetos com menos estímulos sonoros e menor densidade de desvios.
- **Modo Canhoto**: Espelha os controles do HUD do mapa para alcance facilitado com uma única mão.
- **Filtro "Ver Barreiras"**: Exibe pontos inacessíveis em vermelho para auditoria e conscientização cívica.

---

## 🚀 Principais Funcionalidades

1. **Mapa Interativo Gratuito (Sem API Key)**: Construído com OSMDroid (OpenStreetMap) e satélite Esri, com GPS em tempo real, anel de precisão, bússola e modo economia de bateria.
2. **Busca Unificada em Sergipe**: Pesquisa por nomes de locais, pontos históricos, bairros, coordenadas e endereços via Geocoder.
3. **Roteamento Inteligente e Desvios Dinâmicos**: Navegação passo a passo a pé ou de carro com desvios automáticos de alertas ativos (obras, rampas obstruídas, elevadores parados).
4. **Alertas Colaborativos Estilo Waze**: Comunidade reporta obstáculos temporários (*carro na rampa*, *obra na calçada*, *elevador em manutenção*).
5. **Confirmação Rápida Pós-Visita (1 Toque)**: Validação rápida da veracidade das informações com contador público persistido.
6. **Gamificação e Missões Cívicas**: Mapeie rampas, calçadas e pisos táteis para subir no **Ranking de Contribuidores**.
7. **Portal Empresarial ao Vivo**: Estabelecimentos e órgãos públicos cadastram checklists de acessibilidade, entradas acessíveis e atualizam status em tempo real.
8. **Assistente de Comandos por Voz**: Controle por voz em português para busca de rotas, troca de perfis, ativação de recursos e reporte de alertas.
9. **Modo Offline-First (Room + Overpass)**: Pacotes locais para Aracaju, Estância e Sergipe, rotas salvas em cache e rascunhos com sincronização transparente.
10. **SOS e Compartilhamento Rápido**: Compartilhe localização de emergência via link direto do OpenStreetMap e widget de acesso rápido na tela inicial.

---

## 🛠️ Stack Tecnológica

| Componente | Tecnologia |
|---|---|
| **Linguagem** | Kotlin (100% nativo) |
| **Interface** | Jetpack Compose + Material Design 3 |
| **SDK Suportado** | minSdk 24 • targetSdk 36 |
| **Arquitetura** | MVVM + Clean Architecture (StateFlow / Coroutines) |
| **Mapas & Roteamento** | OSMDroid (OpenStreetMap) + Overpass API |
| **Banco de Dados Local** | Room Database (SQLite + KSP) |
| **Backend & Cloud** | Firebase Firestore (Regras Zero-Trust) + Firebase Auth |
| **Rede & Serialização** | Retrofit 2 + OkHttp 3 + Moshi (KSP) + Coil |

---

## 📲 Como Instalar o APK (Para Avaliadores)

1. Baixe o arquivo `.apk` diretamente na seção [Releases](https://github.com/nsaatanazio-tech/RotaLivre/releases/download/v1.0/RotaLivre.apk).
2. No seu dispositivo Android, toque na notificação de download concluído.
3. Caso solicitado, habilite **"Permitir desta fonte"** para o navegador ou gerenciador de arquivos.
4. Se o Google Play Protect exibir alerta de app não publicado na Play Store, toque em **"Mais detalhes"** ➔ **"Instalar assim mesmo"**.
5. Abra o **RotaLivre** e selecione seu perfil de navegação!
