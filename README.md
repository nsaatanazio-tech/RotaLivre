🚦 RotaLivre — Mobilidade Urbana Inclusiva e Acessível em Sergipe

Android
Kotlin
Jetpack Compose
MinSDK
Offline First
OpenStreetMap

Um aplicativo Android nativo de mapa interativo e navegação colaborativa com foco em autonomia para Pessoas com Deficiência (PCD), alertas comunitários em tempo real e cobertura especializada de Sergipe.

📥 Baixar APK Oficial v1.0.0 • 📖 Release Notes

🎯 Visão Geral do Projeto

O RotaLivre combina a dinâmica de alertas em tempo real (no estilo Waze) com uma camada avançada de acessibilidade urbana, oferecendo roteamento inteligente, verificação colaborativa de rotas e pontos de interesse com foco inicial no estado de Sergipe — cobrindo detalhadamente o Centro de Aracaju, Estância e cidades polo como São Cristóvão, Itabaiana e Lagarto.

♿ Perfis de Navegação e Acessibilidade

O usuário escolhe seu perfil na tela inicial ou alterna a qualquer momento com apenas um toque:

♿ Cadeirante / Mobilidade Reduzida: Avalia rampas de acesso, elevadores, banheiros adaptados, vagas reservadas, circulação ampla e balcões rebaixados. Roteamento exclusivo até as coordenadas da entrada acessível (independente da entrada geral).
👁️ Pessoa Cega / Baixa Visão: Avalia piso tátil, cardápios em Braille, permissão para cão-guia e micro-navegação descritiva. Conta com suporte completo a TalkBack / TTS, bússola falada (em posições de relógio) e vibração háptica direcional.
🧏 Pessoa Surda / Deficiência Auditiva: Avalia atendimento em Libras e sinalização visual. Inclui o Cartão de Comunicação Visual em tela cheia (com frases prontas, leitura em voz alta e Modo Sol de alto brilho).
🌐 Universal (Mapa Normal): Exibe todos os locais e sinaliza visualmente locais sem acessibilidade com marcador vermelho (✕).
Recursos de Conforto e Inclusão
Modo Alto Contraste e Modo Escuro Urbano adaptados para legibilidade sob sol forte.
Escala de Fonte Dinâmica (1.0x a 1.5x) sem quebras de layout.
Modo Calmo: Traça trajetos com menos estímulos sonoros e menor densidade de desvios.
Modo Canhoto: Espelha os controles do HUD do mapa para alcance facilitado com uma única mão.
Filtro "Ver Barreiras": Exibe pontos inacessíveis em vermelho para auditoria e conscientização cívica.
🚀 Principais Funcionalidades
Mapa Interativo Gratuito (Sem API Key): Construído com OSMDroid (OpenStreetMap) e satélite Esri, com GPS em tempo real, anel de precisão, bússola e modo economia de bateria.
Busca Unificada em Sergipe: Pesquisa por nomes de locais, pontos históricos, bairros, coordenadas e endereços via Geocoder.
Roteamento Inteligente e Desvios Dinâmicos: Navegação passo a passo a pé ou de carro com desvios automáticos de alertas ativos (obras, rampas obstruídas, elevadores parados).
Alertas Colaborativos Estilo Waze: Comunidade reporta obstáculos temporários (carro na rampa, obra na calçada, elevador em manutenção).
Confirmação Rápida Pós-Visita (1 Toque): Validação rápida da veracidade das informações com contador público persistido.
Gamificação e Missões Cívicas: Mapeie rampas, calçadas e pisos táteis para subir no Ranking de Contribuidores.
Portal Empresarial ao Vivo: Estabelecimentos e órgãos públicos cadastram checklists de acessibilidade, entradas acessíveis e atualizam status em tempo real.
Assistente de Comandos por Voz: Controle por voz em português para busca de rotas, troca de perfis, ativação de recursos e reporte de alertas.
Modo Offline-First (Room + Overpass): Pacotes locais para Aracaju, Estância e Sergipe, rotas salvas em cache e rascunhos com sincronização transparente.
SOS e Compartilhamento Rápido: Compartilhe localização de emergência via link direto do OpenStreetMap e widget de acesso rápido na tela inicial.
🛠️ Stack Tecnológica
Componente	Tecnologia
Linguagem	Kotlin (100% nativo)
Interface	Jetpack Compose + Material Design 3
SDK Suportado	minSdk 24 • targetSdk 36
Arquitetura	MVVM + Clean Architecture (StateFlow / Coroutines)
Mapas & Roteamento	OSMDroid (OpenStreetMap) + Overpass API
Banco de Dados Local	Room Database (SQLite + KSP)
Backend & Cloud	Firebase Firestore (Regras Zero-Trust) + Firebase Auth
Rede & Serialização	Retrofit 2 + OkHttp 3 + Moshi (KSP) + Coil
📲 Como Instalar o APK (Para Avaliadores)
Baixe o arquivo .apk diretamente na seção Releases.
No seu dispositivo Android, toque na notificação de download concluído.
Caso solicitado, habilite "Permitir desta fonte" para o navegador ou gerenciador de arquivos.
Se o Google Play Protect exibir alerta de app não publicado na Play Store, toque em "Mais detalhes" ➔ "Instalar assim mesmo".
Abra o RotaLivre e selecione seu perfil de navegação!
