# LED Pisca

App Android que imita o LED de notificação dos celulares antigos.

- **Tela desbloqueada:** um ponto colorido pisca na posição escolhida (por exemplo, ao lado da câmera frontal).
- **Tela bloqueada e acesa:** o ponto vira o **ícone do app que notificou**, piscando por cima da tela de bloqueio. Com notificações de vários apps, os ícones se alternam a cada piscada.
- **Tela apagada:** se a opção "Acender a tela em modo LED" estiver ligada, o app acende uma tela preta com brilho baixo e o ícone continua piscando, como um LED de verdade.
- O LED some sozinho quando as notificações são lidas ou dispensadas.

## Opções

| Opção | O que faz |
|---|---|
| Tamanho do ponto | 4 a 48 dp |
| Tamanho do ícone | 16 a 120 dp (tela bloqueada) |
| Velocidade da piscada | de 0,3 s a 4 s por ciclo |
| Estilo | Piscar (liga/desliga), Pulsar (suave) ou Flash curto |
| Cor | 8 cores ou "cor de cada app" |
| Posição | 9 pontos (cantos, bordas, centro) + ajuste fino horizontal e vertical |
| Orientação ao girar | **Fixo no aparelho**: o LED fica sempre no mesmo lugar físico (junto da câmera), mesmo com a tela deitada. **Segue a tela**: o canto escolhido vale para a tela girada |
| Modo LED com tela apagada | liga/desliga, tempo máximo (1 min a sem limite) e brilho |
| Notificações silenciosas | por padrão só piscam as que tocam ou vibram |
| Parar de piscar ao desbloquear | marca como vistas as notificações que já estavam lá |
| Testar | mostra o ponto ou o ícone por 10 s |

Ao mexer em qualquer opção, o LED aparece por 3 segundos para você ver o resultado na hora.

## Como gerar o APK

**Android Studio:** abra a pasta `LedPisca`, espere o Gradle sincronizar e use *Run* com o celular conectado, ou *Build → Build APK(s)*.

**Linha de comando** (precisa do Android SDK e JDK 17+):

```bash
./gradlew assembleRelease
# APK em app/build/outputs/apk/release/app-release.apk
```

O APK de release vem assinado com a chave de debug para instalar direto no aparelho. Troque por uma chave própria se for distribuir.

**GitHub:** suba o projeto para um repositório. O workflow em `.github/workflows/build.yml` gera o APK a cada push (aba *Actions* → artefato `LedPisca-apk`).

## Primeiro uso no celular

1. Instale o APK e abra o **LED Pisca**.
2. **Acesso às notificações** → *Abrir* → ative o LED Pisca.
3. **Desenhar o LED (acessibilidade)** → *Abrir* → em "Apps instalados"/"Serviços baixados", ative o LED Pisca.
4. **Sem restrição de bateria** → *Abrir* → deixe o LED Pisca sem restrição (importante em Samsung, Xiaomi, Motorola etc.).
5. Toque em **Testar ponto** e ajuste posição, tamanho e velocidade.

> **"Configuração restrita" (Android 13+):** apps instalados fora da Play Store ficam bloqueados para acesso às notificações e acessibilidade. Vá em *Informações do app → ⋮ → Permitir configurações restritas* e repita os passos 2 e 3. O app tem um botão que abre essa tela.

## Por que acessibilidade?

Uma sobreposição comum ("aparecer sobre outros apps") fica **escondida atrás da tela de bloqueio**. O serviço de acessibilidade é a única forma de um app desenhar por cima dela. O LED Pisca usa o serviço só para desenhar o ponto e o ícone. Ele não lê o conteúdo da tela (`canRetrieveWindowContent="false"`) e não usa internet (não tem a permissão `INTERNET`).

## Como funciona

| Arquivo | Papel |
|---|---|
| `LedNotificationListener` | Lê as notificações ativas e filtra as que devem piscar: ignora fixas (música, downloads, serviços), silenciosas e as bloqueadas pelo Não perturbe |
| `LedState` | Estado compartilhado: lista de notificações, modo de teste, "já vistas" |
| `LedOverlayService` | Serviço de acessibilidade: decide ponto × ícone × nada, desenha numa janela pequena acima de tudo e abre o modo LED quando a tela apaga |
| `LedView` | Desenha o ponto com brilho ou o ícone e calcula a piscada pelo relógio, então funciona mesmo com as animações do sistema desligadas |
| `LedGeometry` | Posição na tela, incluindo a rotação no modo "fixo no aparelho" |
| `AodActivity` | Tela preta sobre o bloqueio com a tela acesa. Toque duplo sai, o botão liga/desliga apaga até chegar notificação nova e ela apaga sozinha no bolso (sensor de proximidade) ou ao fim do tempo |
| `MainActivity` | Tela de configurações |

## Limitações conhecidas

- **Bateria:** o modo LED com tela apagada mantém a tela ligada (preta, brilho baixo). Em tela OLED o consumo é baixo, mas não é zero. Use o tempo máximo para limitar.
- **Ícone de apps do sistema:** apps sem ícone na gaveta (ex.: serviços do Google) usam o ícone pequeno da notificação ou um círculo colorido.
- **Fabricantes agressivos:** alguns sistemas (MIUI/HyperOS, One UI) podem fechar o serviço. Libere a bateria e, se houver, a opção de "início automático".
- **Tela de bloqueio sem senha ("Nenhum"):** o modo LED com tela apagada só funciona com algum bloqueio (deslizar, PIN, padrão etc.).
- **Android 9 ou anterior:** no fim do tempo, a tela não apaga sozinha. Ela volta para a tela de bloqueio e apaga no tempo normal do sistema.
- O ponto também aparece sobre vídeos e jogos em tela cheia.

Requisitos: Android 8.0 (API 26) ou mais novo. Feito só com a API do Android, sem bibliotecas externas.
