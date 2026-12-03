# StockFlow Android

**Aplicativo nativo do StockFlow para técnicos de campo em empresas de telecomunicações.** O técnico recebe no celular as ordens de serviço atribuídas pelo painel web e devolve o atendimento com materiais utilizados, observação de conclusão e evidências para conferência.

Projeto de conclusão do Bacharelado em Sistemas de Informação da Faculdade de Apucarana (FAP), 2026. Desenvolvido por [Marlon Milton dos Reis](https://github.com/MarlonReist).

**Repositórios** · [API](https://github.com/MarlonReist/stockflow-api) · [Frontend web](https://github.com/MarlonReist/stockflow-frontend) · **Aplicativo Android**

## Fluxo de um atendimento

1. **Minhas OS.** O técnico entra com sua conta e consulta as ordens de serviço (OS) atribuídas a ele.
2. **Execução.** Abre o detalhe, inicia o atendimento, registra quantidades de materiais por almoxarifado, indica um ajudante quando necessário e anexa evidências com a câmera ou a galeria.
3. **Conclusão.** Registra a observação e informa modelo e propriedade do roteador principal se o cadastro estiver incompleto. Quando o cliente já tem roteador cadastrado, o técnico pode manter ou atualizar os dados. O formulário sugere modelos consultando a API.
4. **Histórico.** Consulta atendimentos concluídos dos quais participou como responsável ou ajudante. A lista é paginada e pode ser filtrada por ID da OS, período de conclusão e tipo de serviço. Os detalhes e anexos ficam disponíveis para consulta.

Após a conclusão técnica, a equipe administrativa revisa e finaliza a ordem no painel web.

## Arquitetura do app

```mermaid
flowchart LR
    UI["Telas · Jetpack Compose"] --> VM["ViewModel · ações e estado"]
    VM --> REPO["Repository · acesso aos dados"]
    REPO --> HTTP["Retrofit e OkHttp"]
    HTTP --> API["API REST do StockFlow"]
    VM -->|"StateFlow"| UI
```

As telas observam o estado de carregamento, sucesso e erro. O cliente HTTP usa um interceptor para incluir o JWT da sessão, mantido com DataStore Preferences. Os anexos do histórico são baixados sob demanda para cache privado. Quando precisam de um visualizador externo, são compartilhados temporariamente pelo FileProvider.

**Tecnologias** · Kotlin · Jetpack Compose · Material 3 · Navigation Compose · ViewModel e StateFlow · Retrofit · OkHttp · Gson · DataStore Preferences · Gradle Wrapper.

| O que você quer ver | Código |
| --- | --- |
| Conclusão, materiais e roteador na OS | [DetalheOrdemViewModel](app/src/main/java/com/example/stockflow/ui/ordens/DetalheOrdemViewModel.kt) · [Fluxo do roteador](docs/ROTEADOR_PRINCIPAL_ANDROID.md) |
| Filtros e paginação no histórico | [HistoricoViewModel](app/src/main/java/com/example/stockflow/ui/historico/HistoricoViewModel.kt) · [Contrato do histórico](docs/HISTORICO_OS.md) |
| Contratos da API e autenticação | [StockFlowApi](app/src/main/java/com/example/stockflow/data/remote/StockFlowApi.kt) · [AuthInterceptor](app/src/main/java/com/example/stockflow/data/remote/AuthInterceptor.kt) |
| Armazenamento temporário dos anexos | [HistoricoAnexoCache](app/src/main/java/com/example/stockflow/data/local/HistoricoAnexoCache.kt) |

## Executar localmente

1. Suba o backend conforme o [guia da API](https://github.com/MarlonReist/stockflow-api#executar-localmente). No painel web, use uma conta técnica ativa vinculada a um colaborador e atribua uma OS a ele.
2. Clone o repositório com `git clone https://github.com/MarlonReist/stockflow-android.git` e abra a pasta no Android Studio.
3. Instale o Android SDK 37 e selecione um JDK 25 para o Gradle. O app suporta Android 8.0 (API 26) ou superior. As versões do projeto estão na [configuração do módulo](app/build.gradle.kts), no [catálogo de dependências](gradle/libs.versions.toml) e na [configuração da JVM do Gradle](gradle/gradle-daemon-jvm.properties).
4. Inicie um emulador ou conecte um dispositivo com depuração USB. Execute a variante `debug` pelo Android Studio e entre com a conta técnica.

A [configuração de rede](app/src/main/java/com/example/stockflow/data/remote/RetrofitClient.kt) usa `http://127.0.0.1:8080/`. A tarefa `adbReverse`, vinculada ao build de debug, redireciona essa porta do dispositivo para a porta `8080` do computador. Se o emulador ou aparelho foi conectado depois do build, execute com a API já rodando:

```bash
adb devices
adb reverse tcp:8080 tcp:8080
```

Com mais de um dispositivo conectado, use `adb -s <serial> reverse tcp:8080 tcp:8080`. A configuração de HTTP local é específica da variante de desenvolvimento.

## Testes e APK de depuração

```bash
./gradlew :app:testDebugUnitTest :app:assembleDebug
```

No Windows, use `.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug`. O APK é gerado em `app/build/outputs/apk/debug/app-debug.apk`.

A [suíte local](app/src/test/java/com/example/stockflow) cobre contratos HTTP com respostas simuladas, filtros e paginação do histórico, limpeza do cache de anexos e regras do formulário de conclusão com roteador. Em **03/12/2026**, os **27 testes locais** passaram e o APK de depuração foi gerado. Para verificar o fluxo completo, use uma conta técnica no emulador, conclua uma OS atribuída e confira o resultado no painel web.
