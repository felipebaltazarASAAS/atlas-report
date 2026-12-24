# Checklist de Testes — Atualização de NuGets de Terceiros

> **Como usar este documento**: ao atualizar (ou adicionar) um pacote que não é da Microsoft, vá até a seção do pacote, teste **todos** os itens nas plataformas em que o pacote é referenciado e marque no PR a seção "Checklist de testes de NuGet" (obrigatória quando o diff altera um `PackageReference` de terceiros, regra NUG-001 em `.claude/rules/review-nuget-update.md`). Ao abrir o PR, o workflow `.github/workflows/nuget-update-checklist.yml` comenta só as seções dos pacotes alterados. Atualização de patch/minor de SDK nativo costuma quebrar só em runtime (binding, proguard/linker, entitlements), por isso o build verde não basta.

## Regras gerais (valem para qualquer pacote)

<!-- packages: * -->

- [ ] Ler o changelog do pacote e do SDK nativo que ele embrulha (breaking changes, APIs removidas, mudança de permissões, `minSdk`/iOS mínimo)
- [ ] Testar em **Release** (linker/trimming/AOT e Obfuscar ligados), não só em Debug — vários crashes de binding só aparecem aí
- [ ] Testar em Android **e** iOS quando o pacote existir nas duas plataformas (a tabela abaixo diz onde cada um é referenciado)
- [ ] Testar em ao menos um aparelho Android físico antigo (API baixa) e um iPhone físico; push, NFC, câmera, biometria e Wallet não são confiáveis em emulador/simulador
- [ ] Conferir se o tamanho do APK/IPA e o `.text` do AOT ARM32 não explodiram (ver `docs/android-arm32-aot-plt-entry-crash.md`)
- [ ] Subir o app a frio (cold start) e conferir que não houve regressão perceptível no tempo de inicialização (HOT-003)
- [ ] Se o pacote atualiza dependências transitivas (AndroidX, Google Play Services, Kotlin), abrir as telas que usam essas dependências
- [ ] Conferir `Asaas.Security`: o app continua abrindo em aparelho sem root/sem hook e a detecção continua funcionando

## Onde cada pacote é referenciado

| Pacote | Projeto | Android | iOS |
|---|---|:-:|:-:|
| `Xamarin.Firebase.Core` / `Crashlytics` / `Messaging` | `Asaas.Firebase` | ✅ | — |
| `AdamE.Firebase.iOS.*` (Analytics, CloudMessaging, Core, Crashlytics, Installations) | `Asaas.Firebase` | — | ✅ |
| `Asaas.Analytics` (Segment) | `Asaas.Segment` | ✅ | ✅ |
| `Asaas.Facebook.Maui` | `Asaas.Framework` | ✅ | ✅ |
| `Asaas.RecaptchaEnterprise.Maui` | `Asaas.RecaptchaEnterprise` | ✅ | ✅ |
| `UXCamDotNet` | `Asaas.UXCam`, `AsaasMobile` | ✅ | ✅ |
| `Serilog.Sinks.Datadog.Logs` | `Asaas.Framework` | ✅ | ✅ |
| `Asaas.Zendesk.Android.Maui` / `Asaas.Zendesk.iOS.Maui` / `Square.Retrofit2.ConverterGson` | `Asaas.Zendesk` | ✅ | ✅ |
| `Asaas.Symbiotic.Android.Maui` / `Asaas.Symbiotic.iOS.Maui` | `Asaas.TapOnPhone` | ✅ | ✅ |
| `Asaas.GoogleWallet.Android.Maui` | `Asaas.GoogleWallet` | ✅ | — |
| `Asaas.RootBeer.Android.Maui` | `Asaas.Security` | ✅ | — |
| `Asaas.BarcodeScanning.Native.Maui` | `AsaasMobile.Core`, `AsaasMobile` | ✅ | ✅ |
| `Camera.MAUI` | `Asaas.Framework` | ✅ | ✅ |
| `Xamarin.MediaGallery` | `Asaas.Framework` | ✅ | ✅ |
| `FFImageLoading.Maui` | `Asaas.Framework` | ✅ | ✅ |
| `Plugin.Fingerprint_CalcDP_Maui` | `AsaasMobile.Core`, `AsaasMobile` | ✅ | ✅ |
| `Xamarin.Google.Android.Play.App.Update.Ktx` | `Asaas.Framework` | ✅ | — |
| `Xamarin.GooglePlayServices.Location` / `Tasks` | `Asaas.Framework` | ✅ | — |
| `Otp.NET` | `AsaasMobile.Core`, `AsaasMobile` | ✅ | ✅ |
| `PINView.MAUI` | `AsaasMobile.Core`, `AsaasMobile` | ✅ | ✅ |
| `SkiaSharp.Views.Maui.Controls` / `SkiaSharp.Extended.UI.Maui` | `Asaas.Framework` | ✅ | ✅ |
| `CommunityToolkit.Maui` / `Refractored.MvvmHelpers` | vários | ✅ | ✅ |
| `Atlas.DesignTokens` / `Fonts` / `Illustrations` | `Asaas.Styleguide` e outros | ✅ | ✅ |

> Os pacotes `Asaas.*.Maui` são bindings internos (repositório `maui-projects`) sobre SDKs de terceiros. Atualizar a versão do binding é atualizar o SDK nativo: a checklist do SDK vale. Ver `docs/create-binding-integration.md`.

---

## 1. Firebase (`Xamarin.Firebase.*` Android / `AdamE.Firebase.iOS.*` iOS)

<!-- packages: Xamarin.Firebase.*, AdamE.Firebase.* -->

Atualizar só uma plataforma exige testar só aquela; atualizar as duas exige testar nas duas.

**Crashlytics**
- [ ] Forçar um crash fatal (build de teste) e confirmar que o relatório chega no console do Crashlytics após reabrir o app
- [ ] Forçar um erro não fatal (`FirebaseCrashlyticsManager`) e confirmar que chega
- [ ] Stack trace aparece simbolicado/legível (iOS: dSYM enviado; Android: mapping/Obfuscar não quebrou)
- [ ] `SetUserId` e chaves customizadas aparecem no relatório
- [ ] Versão e build do app corretos no relatório
- [ ] Crashlytics respeita a coleta ligada/desligada conforme a configuração do app

**Messaging / Push (FCM, APNs)**
- [ ] Token FCM é gerado e enviado ao backend após login (Android e iOS)
- [ ] Push chega com app em **foreground**, **background** e **encerrado** (nas duas plataformas)
- [ ] Tocar na notificação abre a tela/deep link correto em cada um dos três estados
- [ ] Push com imagem, com ação e com dados customizados (`PushNotificationMessage`) renderiza e trata o payload
- [ ] Permissão de notificação: primeiro pedido, negada, concedida depois nas configurações (iOS e Android 13+)
- [ ] Canal de notificação Android correto (som, importância, ícone)
- [ ] Rastreio de interação com push (`PushNotificationTrackManager`) dispara os eventos de recebido/aberto
- [ ] Logout e novo login: token antigo deixa de receber push da conta anterior
- [ ] iOS: `FrameworkAppDelegate` / `PushNotificationCenterDelegate` continuam sendo chamados (registro de APNs, `didReceiveRemoteNotification`)

**Analytics / Installations**
- [ ] Evento de teste aparece no DebugView do Firebase (Android e iOS)
- [ ] Propriedades de usuário enviadas corretamente
- [ ] Firebase Installations ID gerado sem erro no log (iOS)

**Geral**
- [ ] `google-services.json` e `GoogleService-Info.plist` de dev e prod continuam válidos com a nova versão
- [ ] App abre sem crash no boot (inicialização do Firebase no `MauiProgram`/`AppDelegate`)

## 2. Segment (`Asaas.Analytics`)

<!-- packages: Asaas.Analytics -->

- [ ] Eventos `Track`, `Screen` e `Identify` chegam no Segment (debugger/fonte de teste) em Android e iOS
- [ ] Propriedades dos eventos e `userId`/`anonymousId` corretos
- [ ] Eventos enviados em background/ao fechar o app não são perdidos (flush)
- [ ] Integração com destinos continua entregando (ex.: eventos de conversão)
- [ ] Opt-out/consentimento respeitado, se aplicável

## 3. Meta / Facebook (`Asaas.Facebook.Maui`)

<!-- packages: Asaas.Facebook.Maui -->

- [ ] App Events (`MetaAppEventsImpl`) chegam no Events Manager de teste em Android e iOS
- [ ] Ids da app Meta de Development/Production (`FacebookConfig`) continuam sendo aplicados
- [ ] ATT (iOS): prompt aparece uma vez e o evento respeita a escolha do usuário
- [ ] App não crasha no boot com `facebook.xml` / `Info.plist` parciais

## 4. UXCam (`UXCamDotNet`)

<!-- packages: UXCamDotNet -->

- [ ] Sessão é gravada e aparece no dashboard (Android e iOS)
- [ ] Telas sensíveis (senha, token, dados de cartão, documentos) continuam ocultadas na gravação
- [ ] Navegação entre telas gera os eventos de tela corretos (`ViewModelLifecycleManager`)
- [ ] Com `UXCamEnabled=false` o app usa o `NoOpUXCam` e não inicializa o SDK
- [ ] Sem degradação de fluidez de scroll em listas longas com a gravação ligada

## 5. Datadog (`Serilog.Sinks.Datadog.Logs`)

<!-- packages: Serilog.Sinks.Datadog.Logs -->

- [ ] Logs chegam no Datadog com tags/ambiente/versão corretos
- [ ] Não há recriação do logger a cada chamada (HOT-001) — conferir `DatadogLogger`
- [ ] Sem I/O bloqueante no boot (HOT-003) e sem ANR ao abrir a Home
- [ ] Volume de logs não aumentou de forma anormal

## 6. Zendesk (`Asaas.Zendesk.*`, `Square.Retrofit2.ConverterGson`)

<!-- packages: Asaas.Zendesk.*, Square.Retrofit2.* -->

- [ ] Abrir o atendimento/chat a partir do app em Android e iOS
- [ ] Identidade do usuário (nome, e-mail, campos customizados) enviada corretamente
- [ ] Enviar mensagem e anexo (foto/arquivo) e receber resposta do agente
- [ ] Notificação/badge de mensagem nova do atendimento
- [ ] Voltar do chat para o app mantém o estado de navegação
- [ ] Tema, textos e idioma (pt-BR) do chat corretos

## 7. Tap On Phone (`Asaas.Symbiotic.*`)

<!-- packages: Asaas.Symbiotic.* -->

- [ ] Compatibilidade do aparelho (`OnDeviceCompatibilityChecked`) retorna corretamente em aparelho compatível e incompatível
- [ ] Ativação do terminal e carregamento da configuração (`UserTerminalConfig`)
- [ ] NFC ligado/desligado: mensagem correta nas duas situações
- [ ] Pagamento aprovado (débito, crédito, parcelado) ponta a ponta em ambiente de teste
- [ ] Pagamento recusado, cancelado pelo usuário e aproximação com falha
- [ ] Estorno/cancelamento de transação
- [ ] Voltar do background durante um pagamento não deixa a tela travada
- [ ] iOS: handlers de inicialização/ativação e tela de ajuda do Tap to Pay funcionam, entitlement continua válido
- [ ] Android: permissões e `Activity`/manifest do SDK continuam mesclados no build

## 8. Google Wallet (`Asaas.GoogleWallet.Android.Maui`)

<!-- packages: Asaas.GoogleWallet.* -->

- [ ] Botão "Adicionar à Google Wallet" aparece só em aparelho/conta elegível
- [ ] Provisionamento de cartão ponta a ponta (`GoogleWalletActivationActivity`) e retorno do resultado
- [ ] Cartão já adicionado, ativação cancelada e erro de provisionamento exibem o estado correto
- [ ] Deep link de ativação (`GoogleWalletActivationDeepLink`) volta para o app
- [ ] iOS: botão não aparece e o app não quebra (pacote só existe no Android)

## 9. RootBeer (`Asaas.RootBeer.Android.Maui`)

<!-- packages: Asaas.RootBeer.* -->

- [ ] Aparelho sem root: app abre normalmente
- [ ] Aparelho com root (ou emulador com `su`): detecção bloqueia/sinaliza conforme a política atual
- [ ] Nenhum falso positivo em aparelhos de fabricantes variados (Xiaomi, Samsung, Motorola)
- [ ] Obfuscar não removeu/renomeou chamadas usadas pela detecção

## 10. Câmera, scanner e mídia

<!-- packages: Asaas.BarcodeScanning.*, Camera.MAUI, Xamarin.MediaGallery, FFImageLoading.* -->

**Scanner de código (`Asaas.BarcodeScanning.Native.Maui`)**
- [ ] Ler código de barras de boleto (Bill scanner) em Android e iOS
- [ ] Ler QR Code Pix (Pix QR Code scanner)
- [ ] Permissão de câmera: primeira vez, negada, concedida nas configurações
- [ ] Lanterna, foco e leitura em ambiente com pouca luz
- [ ] Sair da tela e voltar não deixa a câmera presa/preta

**Câmera (`Camera.MAUI`)**
- [ ] Captura de documento no onboarding (frente/verso/outros) em Android e iOS
- [ ] Selfie/câmera frontal e troca de câmera
- [ ] Orientação, proporção da prévia e overlay alinhados com a foto salva
- [ ] Sem vazamento de memória ao abrir/fechar a câmera várias vezes

**Galeria (`Xamarin.MediaGallery`)**
- [ ] Escolher foto da galeria e tirar foto (`MediaPickerManager`) em Android e iOS
- [ ] Permissões de fotos (iOS: acesso limitado e total; Android 13+: photo picker)
- [ ] Foto grande (>10 MB) e formatos HEIC/JPEG/PNG

**Imagens (`FFImageLoading.Maui`)**
- [ ] Imagens remotas carregam e fazem cache (checkout, anexos, onboarding)
- [ ] Placeholder e imagem de erro corretos
- [ ] Rolagem de lista com muitas imagens sem travar nem consumir memória em excesso
- [ ] Imagens locais/SVG nos mesmos pontos de uso continuam renderizando

## 11. Biometria (`Plugin.Fingerprint_CalcDP_Maui`)

<!-- packages: Plugin.Fingerprint* -->

- [ ] Login com digital/Face ID em Android e iOS
- [ ] Biometria cancelada, falha e bloqueio por excesso de tentativas
- [ ] Aparelho sem biometria cadastrada / sem hardware: fallback correto
- [ ] Ação crítica (Pix, transferência) pedindo biometria
- [ ] Alterar biometria no aparelho (adicionar digital): comportamento esperado de invalidação
- [ ] iOS: `NSFaceIDUsageDescription` presente e prompt exibido

## 12. Google Play Services (Android)

<!-- packages: Xamarin.Google.Android.Play.*, Xamarin.GooglePlayServices.* -->

**In-app update (`Play.App.Update.Ktx`)**
- [ ] Com versão mais nova na Play Store (faixa interna): atualização flexível/imediata é oferecida e conclui
- [ ] Sem atualização disponível: nada é exibido

**Localização (`GooglePlayServices.Location` / `Tasks`)**
- [ ] Obter localização atual (`DeviceLocationImpl`) com permissão concedida, negada e "apenas desta vez"
- [ ] Localização com GPS desligado: fluxo de erro/solicitação de ativação
- [ ] Fluxos que dependem de localização (antifraude, Tap On Phone) continuam funcionando

## 13. Autenticação (TOTP)

<!-- packages: Otp.NET -->

**Otp.NET**
- [ ] Código TOTP gerado igual ao de um app autenticador de referência (mesmo segredo, mesma janela de 30 s)
- [ ] Token do app (MFA/ação crítica) é aceito pelo backend

## 14. UI de terceiros

<!-- packages: SkiaSharp.*, HarfBuzzSharp*, PINView.MAUI, CommunityToolkit.Maui, Refractored.MvvmHelpers, Atlas.* -->

**SkiaSharp / Shimmer**
- [ ] Shimmer/skeleton renderiza e anima em Android e iOS, em tema claro e escuro
- [ ] Sem crash por libs nativas (`libSkiaSharp`/`libHarfBuzzSharp`) em Release, incluindo ARM32
- [ ] Versões de `SkiaSharp` e `HarfBuzzSharp` continuam alinhadas

**CommunityToolkit.Maui / Refractored.MvvmHelpers**
- [ ] Popups, Snackbar, Toast, behaviors e converters usados pelo app continuam funcionando
- [ ] Telas com `ObservableRangeCollection` (listas paginadas) adicionam/removem itens sem erro

**Atlas Design System (`Atlas.DesignTokens`, `Fonts`, `Illustrations`)**
- [ ] Fontes carregam corretamente (sem fallback de fonte do sistema)
- [ ] Cores e tokens em tema claro e escuro
- [ ] Ilustrações e ícones renderizam, sem ausentes
- [ ] Rodar o relatório de adoção do Atlas, se a versão mudou de major/minor

## 15. reCAPTCHA Enterprise (`Asaas.RecaptchaEnterprise.Maui`)

<!-- packages: Asaas.RecaptchaEnterprise.* -->

- [ ] Login completo (e-mail e senha) em Android e iOS gera o token e o backend o aceita (`valid=true`, action `checkCell`)
- [ ] Cadastro em Android e iOS envia o token na checagem do e-mail (action `validateEmailInUse`) e na criação da conta (action `saveCustomer`)
- [ ] Sem rede ou em modo avião: o login segue sem token e o app não quebra
- [ ] Rede lenta: o login não espera mais que o timeout (10 s) pelo token
- [ ] Sem chave do reCAPTCHA nos segredos: o login segue sem token, sem exceção
- [ ] Release em aparelho físico: o link nativo do SDK só é exercitado fora do Debug
- [ ] Android: `Xamarin.Google.Android.Recaptcha` continua fixado em `[18.8.0]` (a partir da 18.9.0 o minSdk passa a ser 24)

---

## Roteiro mínimo de regressão (smoke) após qualquer atualização

<!-- packages: * -->

- [ ] Cold start → login (senha e biometria) → Home → logout, em Android e iOS, Release
- [ ] Receber um push e abrir pela notificação
- [ ] Forçar um crash e ver chegar no Crashlytics
- [ ] Navegar por 5 telas diferentes e conferir eventos no Segment
- [ ] Abrir o scanner de boleto/QR Code Pix
- [ ] Abrir o chat de atendimento (Zendesk)
- [ ] Conferir no Datadog/Crashlytics que não surgiram erros novos após o build de teste

## Registro no PR

Preencha na descrição do PR (seção "Checklist de testes de NuGet" do template):

```
- [x] Sim, executei o checklist de testes de NuGet (`docs/nuget-update-testing-checklist.md`).

- Pacotes: `<pacote> <versão antiga> → <versão nova>` (Android, iOS ou ambos)
- Seções do checklist executadas: <números das seções, ex.: 1, 4>
- Dispositivos testados (build Release): Android `<modelo / API>`, iOS `<modelo / versão>`
```
