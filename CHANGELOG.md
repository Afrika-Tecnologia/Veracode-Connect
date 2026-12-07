# Changelog

Todas as mudanças notáveis deste projeto serão documentadas neste arquivo.

O formato é baseado no [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/) e este projeto adota [Versionamento Semântico](https://semver.org/lang/pt-BR/spec/v2.0.0.html).

## [Unreleased]

## [1.9.4] - 2026-12-07

### Fixed

- O `ensure-runtime` passa a rodar antes de qualquer step que use Node.js. Na 1.9.3, o primeiro step (`error_log_init`) chamava `node` para preparar o resumo do job antes de o `ensure-runtime` instalar o Node. Em runners sem Node no PATH, como alguns self-hosted, o step falhava com `node: command not found`, o `START_MARKER` não era criado e o diagnóstico de falhas técnicas saía sem ID (`veracode-connect-error-` / `unknown-run`). Sem o marker, o Pipeline Scan aparecia como falha técnica (warning) mesmo tendo rodado. Agora o `error_log_init` só cria o marker e o ID, em bash puro, e a preparação do resumo virou um step próprio (`summary_init`), logo depois do `ensure-runtime`.
- O `ensure-runtime` deixa de exigir `sudo`. O Node.js e o `jq` baixados vão para o `$RUNNER_TEMP`, e o package manager só usa `sudo` quando o runner não roda como root. Antes, runners em container rodando como root sem `sudo` não conseguiam instalar nada.
- Sem `curl`, o download do Node.js e do `jq` passa a usar `wget`. Antes, o aviso dizia que a action continuaria com `wget`, mas o download do Node exigia `curl`. O tarball `.tar.xz` só é escolhido quando o runner tem `xz` (senão, `.tar.gz`), e a busca da versão do Node deixa de usar `grep -P`, que não existe no BusyBox.
- O fluxo `portal_afrika` deixa de depender de `python3` para codificar o nome do repositório na URL e passa a usar o Node.js garantido pelo `ensure-runtime`.
- O `ensure-runtime` tenta instalar o `unzip`, usado para validar o Pipeline Scan no cache de ferramentas. Se não conseguir, só emite um aviso: o Pipeline Scan continua rodando, apenas fora do cache.

## [1.9.3] - 2026-11-26

### Changed

- Cada tag passa a congelar a versão inteira, sub-actions incluídas. A partir desta versão, a tag `vX.Y.Z` fica num commit de release, filho do merge na `main`, que só troca as chamadas `Afrika-Tecnologia/Veracode-Connect/internal/<modulo>@v1` por `@vX.Y.Z`. Quem fixa `@vX.Y.Z` roda a raiz e as sub-actions dessa versão; `@vX.Y` acompanha a última `X.Y.Z` e `@v1` continua sendo a última release. Antes, fixar uma versão congelava só a raiz: as sub-actions resolviam pela `v1` e mudavam a cada release.
- Quem fixa a action pelo SHA do commit passa a usar o SHA da tag (o commit de release), que não está na `main`.
- As tags até a `v1.9.2` não mudam: continuam no commit da `main`, e as sub-actions delas seguem resolvendo pela `v1`.

## [1.9.2] - 2026-11-23

### Fixed

- `enable_pipelinescan` (default `'true'`) passa a ser a condição definitiva do Pipeline Scan em qualquer `baseline_mode`. Antes, `baseline_mode: 'repo'` ou `'portal_afrika'` rodava o Pipeline Scan mesmo com `enable_pipelinescan: 'false'`. Agora, com a flag desligada, nenhum fluxo de Pipeline Scan roda: o artefato não é preparado só para ele, a ferramenta não entra no cache, o output `pipeline_status` fica `pipeline_scan_disabled` e o output `has_baseline` fica `'false'`, porque o baseline do Pipeline Scan não é consultado.
- Quem usa `enable_pipelinescan: 'false'` com `baseline_mode: 'repo'` ou `'portal_afrika'` e quer manter o Pipeline Scan precisa passar `enable_pipelinescan: 'true'` ou remover o input. SCA, IaC/Secrets e Upload & Scan não mudam, e os baselines SCA e IaC/Secrets do modo `repo` continuam funcionando com o Pipeline Scan desligado.
- Com o Pipeline Scan desligado, `scan_file` só é exigido quando o Upload & Scan está ativo, e `portal_afrika_api_key` deixa de ser exigido no modo `portal_afrika`. Um aviso no log informa que o modo `portal_afrika` fica sem efeito, e uma nota informa que o modo `repo` segue valendo só para os baselines SCA e IaC/Secrets.
- As listas de findings dos cards SCA e IaC/Secrets, no summary e no comentário do PR, passam a seguir a ordem Very High, High, Medium, Low e Very Low; no SCA, dentro da mesma severidade, o maior score CVSS vem primeiro. Sem baseline comparado, a lista saía na ordem interna dos fingerprints, com as severidades misturadas. A tabela de findings bloqueados por `fail_on_cve` segue a mesma ordem.

## [1.9.1] - 2026-11-18

### Fixed

- A geração do summary do SCA e do IaC/Secrets deixa de falhar com `cvssBand is not a function` e `normalizeSeverity is not a function`, respectivamente. Na 1.9.0, o script do summary e o módulo de baseline importavam um do outro e, sempre que não havia baseline comparado (baseline desligado ou ainda não gravado), o módulo de baseline recebia as funções antes de elas serem exportadas.

## [1.9.0] - 2026-11-05

### Added

- Baseline IaC/Secrets (`enable_iac_baseline`, default `'false'`, somente `baseline_mode: 'repo'`). A primeira execução elegível grava `<org>/<repo>/iac-baseline.json` no repositório de baseline, uma única vez. Nas seguintes, cada finding é classificado em novo que afeta a política, novo que não afeta ou backlog; só os novos reprovados pela política de `iac_policy` bloqueiam. O card IaC do summary e do PR mostra os três grupos por severidade. Outputs `iac_baseline_status`, `has_iac_baseline` e `iac_new_policy_count`.
- Baseline SCA (`enable_sca_baseline`, default `'false'`, somente `baseline_mode: 'repo'`). Grava `<org>/<repo>/sca-baseline.json` uma única vez e classifica cada vulnerabilidade x biblioteca em novo que afeta a política (severidade em `sca_fail_on_severity` ou CVE de `fail_on_cve`), novo que não afeta ou backlog; com baseline comparado só os novos que afetam bloqueiam. Inputs `enable_sca_baseline` e `sca_fail_on_severity`; outputs `sca_baseline_status`, `has_sca_baseline` e `sca_new_policy_count`.
- `internal/baseline-store`: autenticação GitHub App/PAT e leitura/gravação no repositório de baseline compartilhadas por Repo Baseline, IaC e SCA. A leitura passa a aceitar arquivos acima de 1 MB.
- Workflow `Testes`: roda `npm test` em push e PR para a `main` e confere que `package.json`, `package-lock.json` e o topo do CHANGELOG têm a mesma versão.
- `package-lock.json` passa a ser versionado.

### Changed

- Cards SAST, SCA e IaC (summary e comentário do PR) num único padrão: uma tabela com uma linha por grupo e as severidades nas colunas (`internal/summary-table`). Com baseline comparado, os grupos são novos que afetam a política, novos que não afetam e backlog; sem baseline, a linha de vulnerabilidades e, no SAST com `veracode_policy_name` e no IaC com `iac_policy`, a das que afetam a política. O SCA sem baseline mostra só as vulnerabilidades. Saem as notas de seed, o veredito da política no card IaC ("Passou"/"Não passou"), a linha "Issues GitHub habilitado" e a tabela de bibliotecas do SCA.
- Resumo Final (summary e comentário do PR) mostra apenas o link de acesso e a tabela de status: saem os avisos "Build travado…", "esteira preservada" e "Todos os checks ativos passaram".
- Summary do Auto Packager mostra apenas a tabela de artefatos.
- Card SAST com baseline (Repo e Portal Afrika, summary e comentário do PR) no mesmo formato do baseline IaC: uma tabela por severidade com novos que afetam a política (`filtered_results.json`), novos que não afetam e backlog, mais o detalhamento de cada grupo. Substitui as tabelas "Vulnerabilidades Bloqueantes de Esteira" e "Todas Vulnerabilidades"; o critério de bloqueio não muda.
- O README passa a apresentar a action e as funcionalidades principais (Baseline para SAST, Baseline para SCA, Bloqueio por CVE no SCA e Baseline para IaC/Secrets). A referência técnica (configuração, baselines, bloqueio, cache, diagnóstico, inputs e outputs) vai para `docs/`, sem mudança de conteúdo. O output `cve_blocked_count` passa a ser documentado.
- Os exemplos de workflow fixam `actions/checkout` por SHA.
- O workflow de release cria o release com a seção da versão no `CHANGELOG.md` quando ele ainda não existe, em vez das notas geradas automaticamente pelo GitHub, e deixa de usar `softprops/action-gh-release`.
- O lint de workflows fixa a versão do actionlint (`1.7.12`) e o script de instalação por SHA, e passa a reprovar o check quando encontra erro (antes, `|| true` ignorava qualquer erro).
- `CHANGELOG.md` padronizado: ordem fixa das seções, acentuação, bullets de um nível e avisos como itens das seções, sem mudança de conteúdo.

### Removed

- Scripts de release de `.github/scripts/`; o tagueamento passa a ser feito pelas ferramentas de desenvolvimento do mantenedor.

### Fixed

- `fail_on_cve` não bloqueava com `create_issues: false` (padrão): a action oficial do SCA só gerava `scaResults.json` com `create-issues`, e o gate de CVE lia apenas o JSON. Agora a action oficial roda com `sca_fix_enabled: true` (JSON e texto no mesmo scan) e o gate usa `scaResults.txt` quando o JSON falta.
- `fail_on_severity` com mais de uma severidade (ex.: `Very High, High`) quebrava o Pipeline Scan com baseline: a action oficial monta o comando sem aspas e o `pipeline-scan.jar` abortava com `unrecognized arguments`, deixando o SAST sem resultado. O valor agora é validado no `validate-inputs` (Very High, High, Medium, Low, Very Low, Informational) e repassado entre aspas; severidade desconhecida falha na validação.

## [1.8.2] - 2026-11-04

### Added

- Novo `internal/toolchain`: baixa uma única vez a Veracode CLI, o `pipeline-scan-LATEST.zip` e o agente SCA, verifica a integridade (sha256 pinado em `internal/toolchain/tools.json` para a CLI), salva no `actions/cache` logo após o download e instala um shim de `curl` que serve essas URLs às actions oficiais sem rede. Com cache aquecido, um run deixa de fazer até 12 downloads do Pipeline Scan, 2 da CLI e 3 do agente SCA. Falhas de download/verificação e runners não Linux mantêm o download direto das actions oficiais.
- Novo `internal/dependency-cache`: restaura `~/.m2`/`~/.gradle` antes do SCA e do Auto Packager e salva depois do Upload & Scan (mesmo com a esteira bloqueada), com chave pelo hash dos arquivos de build JVM. Opcionalmente gera um `~/.m2/settings.xml` temporário com mirror (`maven_mirror_url`), sem sobrescrever um existente e removendo-o ao final.
- Inputs `enable_tools_cache`, `tools_cache_refresh`, `tools_mirror_url`, `cache_dependencies`, `maven_mirror_url`, `maven_mirror_of`, `maven_mirror_username` e `maven_mirror_password`, validados no `validate-inputs`.

### Changed

- Veracode CLI unificada na versão pinada `2.54.1` para IaC e Auto Packager (antes: IaC com `LATEST` e Auto Packager com `2.51.2`).
- O shim do wrapper Java do Upload & Scan delega ao próximo `curl`/`wget` do `PATH` em vez de `/usr/bin/curl`, encadeando com o shim do toolchain quando o Connect é chamado mais de uma vez no mesmo job.

### Fixed

- Auto Packager deixa de instalar a Veracode CLI na raiz do workspace. O instalador oficial gravava ali `veracode`, `LICENSE` e `README` (sobrescrevendo um `LICENSE` do repositório analisado) e o workspace entrava no `PATH`. Sem toolchain, a CLI vai para `$RUNNER_TEMP/veracode-connect-cli`.

## [1.8.1] - 2026-10-29

### Added

- Novo input `bypass` (default `'false'`). Com `'true'`, os scans seguem os demais inputs e os achados continuam no summary, mas a esteira não bloqueia por `policy_fail`, `fail_build`, `fail_on_cve`, `fail_on_severity`, política IaC ou violação de Pipeline/baseline. Com `enable_upload_scan: 'true'`, o Upload & Scan ignora a sandbox configurada e envia o artefato para a sandbox chamada `bypass`.

## [1.8.0] - 2026-10-23

### Added

- Novo input `fail_on_cve`: após o SCA, compara o `scaResults.json` com uma lista de CVEs exatos (separados por vírgula, espaço ou quebra de linha). Com match e `policy_fail=true`, o SCA fica `failure` e, com `fail_build=true`, a esteira bloqueia ao final. O summary e o comentário do PR exibem **Findings bloqueados por CVE** acima de **Findings do SCA**. Output `cve_blocked_count` expõe a quantidade de matches.

## [1.7.5] - 2026-10-14

### Added

- Testes para elegibilidade do baseline em PRs destinados a `main`, `master` e branches padrão customizadas, bloqueio de destinos diferentes e gravação/leitura de baseline vazio.

### Changed

- Os fluxos Repo Baseline e Portal Afrika permitem gravar o baseline após um scan válido em PR destinado à `default_branch` do repositório analisado, além das execuções nessa branch. A comparação usa a branch de destino do PR e independe do nome da branch padrão. Em PRs, a gravação ocorre antes do merge; scans válidos sem vulnerabilidades também podem registrar um baseline vazio. PRs destinados a outras branches e eventos sem `default_branch` não autorizam o seed; erros de scan continuam impedindo a gravação.

## [1.7.4] - 2026-10-06

### Fixed

- Nos fluxos Repo Baseline e Portal Afrika, findings do Pipeline Scan deixam de bloquear por política enquanto não existe baseline registrado sendo utilizado pelo scan. A criação do primeiro baseline após o scan não ativa bloqueio na mesma execução. Status, avisos e Resumo Final passam a refletir essa fase inicial; violações com baseline utilizado continuam bloqueantes ao final.

## [1.7.3] - 2026-10-06

### Changed

- Removidos os links automáticos de relatório SCA e de plataforma do Upload & Scan do summary e do comentário do PR. O novo input `veracode_url`, com padrão `https://analysiscenter.veracode.com/`, define o único link de acesso exibido logo abaixo de **Veracode Connect — Resumo Final**: **Link de acesso para Veracode: Acesse Aqui**.

### Fixed

- Scans que não conseguem executar ou produzir resultados passam a aparecer como `⚠️ Warning` no Resumo Final e no comentário do PR, sem bloqueio por ausência de resultado. O SCA preserva os avisos existentes e exige resultado com bibliotecas analisadas para considerar a falha oficial bloqueante; artefatos anteriores são removidos antes de cada execução.
- Erros técnicos de execução/avaliação IaC e de Upload & Scan ficam amarelos. Violações confirmadas de policy/baseline continuam vermelhas e bloqueiam somente ao final quando os inputs de bloqueio estão habilitados.

## [1.7.2] - 2026-10-06

### Fixed

- O último Resumo Final e o comentário do PR consolidam os scans executados por chamadas anteriores do Connect no mesmo job. O Pipeline aparece como **Pipeline Scan (Repo Baseline)** ou **Pipeline Scan (Portal Afrika Baseline)** e seu detalhamento é preservado quando a chamada seguinte executa somente SCA/IaC. Resultados de outros jobs, execuções e tentativas não são reutilizados; uma nova execução do mesmo scan substitui seu detalhamento anterior.
- O summary SAST e o comentário do PR passam a listar como **Vulnerabilidades Bloqueantes de Esteira** somente os findings de `filtered_results.json`, que o Pipeline Scan seleciona pelos critérios da política após aplicar o baseline. Novos findings fora da política permanecem apenas na tabela completa; um resultado filtrado vazio não é substituído pela comparação local com o baseline. Resultado filtrado ausente ou inválido gera aviso de bloqueantes indisponíveis.

## [1.7.1] - 2026-10-05

### Fixed

- Corrigida a leitura dos argumentos do avaliador de política IaC. A chamada usada pela action passa a interpretar `results.json` e o código de saída do CLI nas posições corretas, preservando a reprovação em vez de classificá-la como erro de leitura. Com `policy_fail` e `fail_build` habilitados, a política reprovada bloqueia no último step, depois do resumo e dos demais scans.
- O summary IaC e o comentário consolidado do PR passam a incluir os findings de `secrets` e `configs`, junto com as vulnerabilidades de dependências. O detalhamento mostra regra, título e arquivo/linha, sem publicar os campos `Code` ou `Match` dos secrets; metadados são escapados para preservar as tabelas Markdown.
- Adicionados testes que executam a chamada Bash real da action para políticas aprovadas/reprovadas, erro técnico e JSON inválido, além de regressões para a contagem de regras customizadas no summary e no PR.

## [1.7.0] - 2026-10-02

### Changed

- O SCA recebe `policy_fail` em `breakBuildOnPolicyFindings`. Uma falha da action oficial aparece no summary e no comentário do PR e bloqueia somente no último step quando `policy_fail` e `fail_build` estão habilitados. O scanner oficial também retorna falha por erros técnicos; o summary identifica a causa como falha do SCA.
- Documentada a atribuição da política SCA ao workspace na Veracode: a action oficial não aceita seleção por nome. Para compartilhar a política do Pipeline, ela deve estar atribuída ao workspace do token SCA.

### Fixed

- Com `policy_fail: 'true'` e `fail_build: 'true'`, a reprovação da política IaC também bloqueia a esteira no último step, depois de todos os scans, summary, comentário de PR e diagnóstico. Funciona sem Pipeline Scan e sem atribuir a reprovação IaC a um Pipeline aprovado ou desativado.
- Findings confirmados de policy/baseline do Pipeline Scan bloqueiam ao final mesmo quando outro artefato apresenta erro técnico ou não pode ser analisado. Incidentes técnicos continuam registrados no diagnóstico e, isoladamente, não bloqueiam a esteira.
- Findings de policy/baseline do Pipeline Scan continuam sinalizados no summary mesmo com `policy_fail: 'false'`, preservando a esteira quando o bloqueio está desativado.
- O Resumo Final também é gerado após falha de validação dos inputs. Violações confirmadas do Pipeline aparecem em vermelho mesmo com o bloqueio desativado; falhas de SCA, IaC e Pipeline são consolidadas antes do último step reprovar o job.
- O planejamento do Pipeline Scan remove seus arquivos de resultado anteriores antes dos scans, evitando bloqueio por findings antigos quando a execução atual falha antes de gerar saída.

## [1.6.4] - 2026-10-02

### Changed

- Com `enable_iac_configs: 'true'` e IaC ativo, `veracode.yml` é baixado da raiz do repositório de baseline para a raiz do repositório analisado antes do scan. Reutiliza autenticação GitHub App/PAT e seleção de branch do Repo Baseline, inclusive com `baseline_mode: 'none'`, sem Pipeline Scan ou Auto Packager.
- A validação passa a exigir acesso ao repositório de baseline para regras IaC centralizadas. Arquivo ausente ou falha no download gera aviso e o IaC continua sem as regras customizadas do baseline; um arquivo local não substitui silenciosamente o arquivo solicitado.

## [1.6.3] - 2026-09-30

### Added

- Input `iac_policy` (default `none`) para baixar e aplicar uma política Container/IaC da Veracode durante o scan.
- Output `iac_policy_status` e indicação da aprovação/reprovação da política no resumo final e no comentário consolidado do PR.

### Changed

- A reprovação da política IaC não interrompe o step de scan; o resultado é coletado e o status consolidado passa a sinalizar a reprovação. Erros ao baixar ou avaliar uma política solicitada aparecem como não avaliada e não ficam verdes.

## [1.6.2] - 2026-09-30

### Added

- Input `enable_iac_configs` (default `'false'`) para carregar regras customizadas do `veracode.yml` na raiz do repositório analisado durante o scan IaC/Secrets. Requer `enable_iac: 'true'`.

### Changed

- O scan IaC usa um `HOME` temporário para aplicar somente a configuração selecionada. Se `enable_iac_configs: 'true'` e o arquivo estiver ausente, a action emite um aviso e continua sem regras customizadas.

## [1.6.1] - 2026-09-24

### Added

- Testes de regressão para as severidades em maiúsculas no comentário de IaC e para a atualização do comentário consolidado após mais de 100 comentários no PR.

### Changed

- O comentário de PR reutiliza a mesma contagem de severidades do Step Summary de IaC/Secrets.
- Com `comment_pr: 'true'`, a action percorre todas as páginas de comentários, atualiza o comentário consolidado e limpa os comentários extras de SCA e Container/IaC/Secrets publicados pelo bot.
- `.gitignore` passa a ignorar os diretórios locais `.security-check/`, `.pre-pr/`, `.test-feature/`, `.debug-issue/` e `collector/`.

### Removed

- Relatórios locais antigos de `.pre-pr/`, `.security-check/` e `.test-feature/` deixam de ser versionados.
- Comentários extras de SCA e Container/IaC/Secrets do `github-actions[bot]`, inclusive de execuções anteriores, são removidos ao final do job quando `comment_pr` está ativo. As actions oficiais ainda podem publicá-los temporariamente e gerar notificações.

### Fixed

- O comentário de IaC/Secrets deixa de mostrar todas as severidades zeradas quando `results.json` traz `CRITICAL`, `HIGH`, `MEDIUM` e `LOW` em maiúsculas.
- O comentário consolidado não é duplicado quando seu marcador aparece depois da primeira página de comentários do PR; comentários humanos que citem o marcador são preservados.

## [1.6.0] - 2026-09-23

### Added

- Input `enable_error_logs` (default `'true'`): quando há falha técnica, publica um artefato `veracode-connect-error-*` com `diagnostic.json` por invocação. O diagnóstico identifica run, job, componente, etapa e código do incidente, sem copiar credenciais, respostas da API, findings ou logs brutos. Não exige token novo no workflow chamador; use `'false'` para desativar.
- Captura de falhas técnicas nos steps da action e das sub-actions, incluindo Auto Packager, Pipeline Scan (erro, rate limit e artefato não analisável), SCA (inclusive nenhuma biblioteca analisada), IaC, baseline, Upload & Scan, publicação de resultados e comentário de PR. Tentativas de scan recuperadas pelo retry e findings de policy isolados não geram incidente.

### Changed

- README reescrito como referência de configuração, comportamento, diagnóstico e outputs, sem exemplos de workflow nem detalhes de release.
- Falhas técnicas passam a gerar aviso e deixam a action principal com sucesso, mesmo com `fail_build: 'true'`. O Step Summary e o comentário de PR refletem esse resultado; o artefato de diagnóstico continua sendo publicado quando habilitado.
- O bloqueio da esteira fica restrito a violações de policy com `policy_fail: 'true'` e `fail_build: 'true'`, desde que o fluxo de Pipeline Scan termine com sucesso, todos os slots planejados tenham resultado válido e o `results.json` desta execução esteja presente e válido. Resultados parciais, ausentes ou antigos não acionam o bloqueio.
- O artefato temporário fica no repositório chamador. A coleta do log completo do workflow e o armazenamento em um repositório privado externo dependem de um coletor separado. As sub-actions referenciadas por `@v1` só receberão estas mudanças depois da atualização da tag `v1`.

### Removed

- Workflows antigos da pasta `examples/`; os exemplos serão recriados separadamente.

## [1.5.1] - 2026-09-23

### Fixed

- Auto Packager não reserva slot do Pipeline Scan para artefato sem payload, como um `constants.py` vazio dentro de `python-no-pm.zip`, HTML vazio ou ZIP vazio. O ZIP original continua no Upload & Scan. Se nenhum artefato tiver conteúdo elegível, a seleção falha explicitamente sem criar baseline.
- `No files found for scanning` só é tratado como `unscannable` quando o próprio ZIP comprova ausência de fonte com conteúdo. Falhas em pacotes com fonte real seguem como `scan_error`; nenhum conjunto sem scan válido recebe `results.json` de sucesso artificial.
- Os slots de Pipeline Scan solicitam o resumo textual da Veracode e o publicam junto aos JSONs quando o scanner o produzir, facilitando o diagnóstico de falhas sem resultado JSON.

## [1.5.0] - 2026-09-22

### Changed

- Upload & Scan deixa de baixar o Java API wrapper do Maven Central em runtime. O jar `vosp-api-wrappers-java` fica vendorizado em `internal/veracode-upload-scan/vendor/` (bump manual; ver README da pasta). Shims `curl`/`wget` alimentam a `uploadandscan-action` com metadata/jar locais — evita 429/`undefined.jar`. Requer runner Linux (`ubuntu-latest` / self-hosted Linux).
- A sub-action `Afrika-Tecnologia/Veracode-Connect/internal/veracode-upload-scan@v1` só passa a valer depois que a tag `v1` apontar para este commit.

## [1.4.5] - 2026-09-22

### Changed

- As sub-actions `internal/pipeline-scan-set`, `internal/veracode-sca` e `internal/veracode-iac` só passam a valer depois que a tag `v1` apontar para este commit.

### Fixed

- Pipeline Scan trata `No files found for scanning` / `there are no results to analyze` como `unscannable` (warning): não conta como `scan_error`, não entra no retry e não trava a esteira. Timeout, 429 e demais falhas continuam bloqueando.
- Summary SCA: com `create_issues: true` (ou saída só em `scaResults.json`) as contagens por severidade deixam de sair zeradas — passam a ler o JSON (CVSS → faixa) em vez de grepar o texto ausente.
- Summary IaC/Secrets: severidades `CRITICAL`/`HIGH`/… (uppercase no JSON da Veracode) passam a ser contadas; antes a comparação Title Case deixava todas as linhas em 0.

## [1.4.4] - 2026-09-17

### Changed

- A sub-action `Afrika-Tecnologia/Veracode-Connect/internal/repo-baseline-flow@v1` só passa a valer depois que a tag `v1` apontar para este commit.

### Fixed

- Repo Baseline trata HTTP 422 `Reference cannot be updated` como corrida no store compartilhado e refaz o commit em cima do HEAD novo, no mesmo espírito do `Update is not a fast forward`.

## [1.4.3] - 2026-09-15

### Changed

- Upload & Scan passa `policy` para a `veracode/uploadandscan-action` quando `veracode_policy_name` está preenchido. Vazio continua com a policy do perfil/org. Sem input novo.
- A sub-action `Afrika-Tecnologia/Veracode-Connect/internal/veracode-upload-scan@v1` só passa a enviar a policy depois que a tag `v1` apontar para este commit.

## [1.4.2] - 2026-09-15

### Changed

- Upload & Scan: `failbuild` da action oficial fica **fixo em `true`**. Falha de upload/prescan passa a marcar o step (e o Status do summary) como `failure`. O input `fail_build` do Connect continua só na trava final (`build-gate`).
- Step Summary e comentário de PR deixam de listar **Artefatos analisados** (nome do zip, findings, `scan_id`).
- As sub-actions internas (`veracode-upload-scan`, `auto-packager`, `pipeline-only`, baseline flows, `pr-comment`) só passam a valer depois que a tag `v1` apontar para este commit.

### Fixed

- Upload & Scan em **sandbox**: a `veracode/uploadandscan-action` manda o diretório ao Java wrapper sem concatenar o nome do zip (`FileNotFoundException: Is a directory`). Com 1 arquivo, passa o zip; com 2+, empacota os zips num ZIP STORE em `$RUNNER_TEMP` e envia como arquivo. Sem sandbox, o diretório com barra final segue igual.
- Auto Packager: `git archive` extrai para `$RUNNER_TEMP/veracode-connect-auto-pack/<nome-do-repo>` para a CLI nomear `veracode-auto-pack-<repo>-python.zip` em vez de `veracode-auto-pack-veracode-connect-auto-pack-python.zip`.

## [1.4.1] - 2026-09-15

### Changed

- **Mudança de comportamento.** O Auto Packager deixa de empacotar o workspace do job (onde o Build pode ter gerado `build/`, `target/`, `agent.zip`, venv). Materializa o tree do `github.sha` com `git archive` em `$RUNNER_TEMP` e só então roda `veracode package --source`. Steps posteriores (zip, S3, Docker) não veem esse tree. Quem precisa de binários compilados no mesmo job usa `scan_file`. Submodules não entram no archive.
- A sub-action `Afrika-Tecnologia/Veracode-Connect/internal/auto-packager@v1` só passa a usar o tree limpo depois que a tag `v1` apontar para este commit.

## [1.4.0] - 2026-09-15

### Added

- Sub-action `internal/pipeline-scan-set`: até 6 Pipeline Scans em série (action oficial pinada), pacing (`pipeline_scan_pace_seconds`, default 12), um passe de retry opcional (`pipeline_scan_retry`) e merge deduplicado por `flaw_match`. Sem timeout próprio por slot: vale o default da action oficial da Veracode.
- Inputs `pipeline_scan_max_artifacts` (1–6, default 6), `pipeline_scan_pace_seconds`, `pipeline_scan_retry` e `upload_scan_artifacts` (`all` \| `primary`).
- Manifestos `.veracode-connect/artifacts.json` (decisão por artefato) e `.veracode-connect/scans/manifest.json` (outcome por slot). Step Summary e comentário de PR listam os artefatos analisados.
- Upload & Scan aceita diretório plano com barra final (obrigatório: o upstream concatena `filepath + file` sem separador).

### Changed

- **Mudança de comportamento.** Com 2+ artefatos do Auto Packager, o Veracode Connect deixa de descompactar e remisturar os zips num bundle plano único. Cada artefato original permanece íntegro. O Pipeline Scan roda **um scan em série por artefato** (até 6 slots, pacing de 12s entre starts). O Upload & Scan recebe o diretório `.veracode-connect/upload/` com cópia **byte-idêntica** de todos os zips (um build, N módulos). `results.json` continua unificado para baseline, Portal Afrika, `veracode-flaws-to-issues`, Step Summary e comentário de PR.
- A classificação de artefatos é por **conteúdo** (central directory do ZIP), não pelo sufixo de linguagem no nome. Código forte alinhado às linguagens do Pipeline Scan; HTML/SQL/Perl sozinhos não justificam um slot (seguem no Upload & Scan). `node_modules`/`vendor`/`.venv` saem da contagem de fonte; binários (`.dll`/`.jar`/`.class`) continuam contando em qualquer diretório.
- Policy e erro de scan são classificados pelos arquivos (`filtered-K.json` vs `results-K.json`/`scan_status`), nunca pelo `outcome` do step. `scan_outcome=success` só quando `scan_error_count == 0`.
- Seed de baseline **não é gravado** se algum slot falhou (`scan_error_count != 0`), para não envenenar comparações seguintes com uma união incompleta.
- Repo Baseline deixa de ser write-once: na `default_branch`, após um scan bem-sucedido, o store recebe o `results.json` atual (cria ou substitui `{org}/{repo}/baseline.json`), no mesmo espírito do upload do Portal Afrika. Pull requests continuam só lendo o baseline.
- Atenção — baseline exige re-seed. O baseline gravado a partir do bundle antigo (entradas com prefixo `<nome-do-zip>/…`) não casa com os N zips originais. O primeiro run após 1.4.0 mostra findings antigos como novos. Não é regressão: é consequência de parar de remisturar.
- Procedimento de re-seed (Portal Afrika e modo repo): rode na `default_branch`; o próximo envio de `results.json` regrava o baseline. Não é preciso apagar arquivo no store.
- A sub-action `Afrika-Tecnologia/Veracode-Connect/internal/pipeline-scan-set@v1` só resolve depois que a tag `v1` apontar para este commit (igual às outras internas). Validar na tag **antes** de anunciar: repositório multi-linguagem com 3+ artefatos (N scans, `results.json` unificado), sandbox real conferindo N módulos no mesmo build (confirma o default `upload_scan_artifacts: all`; se o wrapper reenviar o diretório a cada iteração, o mesmo release sai com default `primary`) e um run com baseline legado para confirmar a quebra esperada e o re-seed.

### Removed

- Remistura de artefatos (`flattenArtifacts` / `zipDirectory` / bundle único `.veracode-connect/veracode-packager-bundle.zip`).
- Mensagens `BUNDLE_FAILED` e `MULTIPLE_ARTIFACTS_BUNDLED` do Auto Packager.

## [1.3.14] - 2026-09-14

### Removed

- Fallback silencioso do Auto Packager para `TheDoctor0/zip-release` e para o glob `*.zip` no workspace.

### Fixed

- Auto Packager deixa de selecionar um `.zip` qualquer do workspace quando a Veracode CLI gera artefatos (`veracode-auto-pack-*.zip`, JAR, WAR, APK, etc.). O empacotamento grava só em `.veracode-connect/packaged/`; se esse diretório ficar vazio, o step falha em vez de copiar/renomear outro ZIP para `app.zip` ou acionar o fallback `zip-release`.
- Com vários artefatos da CLI, cada `.zip` é descompactado numa pasta e o conteúdo é reunido num único ZIP plano (JAR/WAR/EAR/APK entram como módulos). Pipeline Scan e Upload & Scan recebem esse arquivo — **sem ZIP aninhado**, que a Veracode não analisa.

## [1.3.13] - 2026-09-14

### Changed

- Step Summary e comentário do PR padronizam severidade em **Very High**, **High**, **Medium**, **Low** e **Very Low** (SCA, IaC/Secrets e Pipeline Scan).
- Com baseline ativo, as tabelas SAST passam a **SAST - Vulnerabilidades Bloqueantes de Esteira** e **SAST - Todas Vulnerabilidades**, cada uma com o detalhamento logo abaixo (`Detalhamento de …`).
- Sem baseline, o Pipeline Scan usa **SAST - Vulnerabilidades** e **Detalhamento de Vulnerabilidades**. SCA e IaC usam **Detalhamento de SCA** e **Detalhamento de IaC / Secrets**.
- O link **Relatório completo no Veracode** (SCA) vai para o bloco **Veracode Connect — Resumo Final**.
- Banner de falha com `fail_build=true`: **Build travado - Falhas detectadas**.

### Removed

- Do Step Summary e do comentário do PR: caminho do store de baseline, aviso de baseline encontrado, **Issues GitHub: desabilitado** e a linha **Status interno** do SCA.

## [1.3.12] - 2026-09-13

### Changed

- Step Summary do job lista os módulos nesta ordem (execução inalterada): Pipeline Scan, SCA, IaC/Secrets, Upload & Scan, Auto Packager e Resumo Final. Cada scan grava um fragmento; o build-gate concatena no fim.
- Comentário do PR alinha títulos, tabelas (severidade com ícones) e o bloco **Resumo Final** ao Step Summary. Pipeline reutiliza o mesmo markdown de Novas/Todas.

### Fixed

- Com baseline ativo, **Novas (pós-baseline)** deixa de ler `filtered_results.json` (a action oficial grava `{"findings":[]}` quando não há fail de policy/severidade). A separação passa a ser `results.json` menos `baseline.json`, pelo `flaw_match` da Veracode. Vale no Step Summary e no comentário do PR.

## [1.3.11] - 2026-09-11

### Added

- Input `baseline_repo_name` (default `Afrika-Veracode-Connect-Baseline`, `required: false`): nome do repositório de store usado no Repo Baseline. O default permanece o valor atual; pode ser alterado se a org usar outro repo.
- Input `baseline_repo_branch` (`required: false`, default vazio): branch do store onde o baseline é lido e gravado. Vazio mantém o comportamento atual (`default_branch` do store, em geral `main`).

## [1.3.10] - 2026-08-26

### Changed

- Com baseline ativo (`portal_afrika` / `repo`), o comentário do PR e o Step Summary do Pipeline Scan passam a destacar **Novas (pós-baseline)** (`filtered_results.json`, por severidade) como tabela a considerar, e mantêm **Todas (este scan)** (`results.json`). No Summary, os detalhes listam primeiro as novas e depois o scan completo.

## [1.3.9] - 2026-08-26

### Added

- Input `comment_pr` (default `'false'`): publica ou atualiza comentário sticky no Pull Request com tabelas resumidas por scan (SAST, SCA, IaC/Secrets, Upload & Scan). Requer `pull-requests: write` no workflow. Fora de PR → skip sem falhar o job.
- Sub-action `internal/pr-comment`: monta markdown a partir dos artefatos no workspace e faz upsert via Issues Comments API (`<!-- veracode-connect-pr-comment -->`).
- Validação antecipada quando `comment_pr: 'true'`: `GITHUB_TOKEN` presente e permissão `pull-requests: write` (probe via API de pull requests/comentários).
- Outputs `artifact_name`, `artifact_size`, `sandbox_name` e `enable_sandbox` em `internal/veracode-upload-scan` para metadados do comentário no PR.
- Catálogo `messages.js` (e testes) nas sub-actions que ainda não tinham: `ensure-runtime`, `resolve-repo` e `resolve-platform-type`.

### Changed

- Logs de operador das sub-actions passam pelo catálogo local `messages.js` (`node "$GITHUB_ACTION_PATH/messages.js" …`), sem texto solto no YAML. Step Summary e `$GITHUB_OUTPUT` continuam no YAML. Bootstrap do `ensure-runtime` (antes do Node existir no PATH) permanece como exceção documentada.

## [1.3.8] - 2026-08-25

### Added

- Input `veracode_sandbox_name`: nome da sandbox no Upload & Scan (`sandboxname` na action Veracode). Obrigatório quando `veracode_sandbox: 'true'`; em modo auto, se omitido mantém o fallback `{branch} - {appname}` (até 80 chars).

## [1.3.7] - 2026-08-24

### Fixed

- Upload & Scan: passa o caminho do **arquivo** `.zip` (absoluto) para `veracode/uploadandscan-action`, como a action espera (`stats.isFile()` → `-filepath` direto). O workaround de diretório isolado (`.veracode-upload`) batia no ramo `isDirectory()`, que concatena `filepath + file` sem `/` e gerava path inválido (`.../.veracode-uploadveracode-scan.zip` → Invalid input / Cannot prescan).

## [1.3.6] - 2026-08-19

### Added

- Sub-action `internal/ensure-runtime`: garante `node` (24.x, binário oficial nodejs.org), `jq` (binário direto do GitHub), `curl` e `git` antes de qualquer step. Suporta `apt-get`, `yum`, `apk` e download direto (runners sem package manager). Roda como step 0 no orquestrador, eliminando instalações avulsas de `jq` nas sub-actions.
- Dependências Veracode atualizadas para Node.js 24: `veracode/veracode-sca` `v2.1.19` → `v2.1.20`; `veracode/uploadandscan-action` `v0.2.2` → `v0.2.3`; `veracode/Veracode-pipeline-scan-action` `v1.0.23`, `veracode/veracode-flaws-to-issues` `v2.2.26` e `veracode/container_iac_secrets_scanning` `v1.0.8` já usavam Node.js 24 nos SHAs pinados.
- Auto Packager: cria `~/.veracode/veracode.yml` vazio se ausente (elimina warning `failed to read config file` da Veracode CLI em runners limpos).

### Changed

- Logs e erros do Repo Baseline em tom técnico (`auth=`, `api=`, `baseline gravado: path sha=`). HTTP 422 de ruleset (exige PR) falha na hora, sem retry.
- Catálogo único de mensagens do Repo Baseline em `internal/repo-baseline-flow/messages.js` (Node `require` + CLI para steps bash).
- Catálogos de mensagens (`messages.js`) em todas as sub-actions: validate-inputs, auto-packager, veracode-sca, veracode-iac, veracode-upload-scan, portal-afrika-baseline-flow, pipeline-only e build-gate. Erros, warnings e logs de sucesso centralizados por chave — mesmo padrão de `repo-baseline-flow/messages.js`.

### Fixed

- Testes e README do Repo Baseline usam apenas fixtures `Afrika-Tecnologia`.

## [1.3.5] - 2026-08-18

### Fixed

- Repo Baseline: o seed deixa de usar `PUT` na Contents API (que devolvia HTTP 409 e era tratado como "arquivo já existe" mesmo com o repo só tendo `README.md`). Agora o seed cria um commit filho via Git Data API em cima do HEAD atual, preservando o README e gravando `{org}/{repo}/baseline.json`. 409 só é write-once se o GET confirmar o arquivo; senão há retry ou falha com o detalhe da API. Em GHES, a leitura do HEAD tenta `/git/ref` e faz fallback para `/git/refs`. O mesmo fluxo vale para github.com, GHEC e GHES.

## [1.3.4] - 2026-08-18

### Fixed

- Upload & Scan: a `veracode/uploadandscan-action` (Node.js) faz `readdir` em `filepath` e falhava com `ENOTDIR` quando recebia o `.zip`. O artefato agora é copiado para um diretório isolado (`.veracode-upload/`) antes do envio.

## [1.3.3] - 2026-08-06

### Changed

- Seed de baseline (Portal Afrika e Repo) só ocorre na `default_branch` do repositório. Em outras branches/PRs, sem baseline existente, o Pipeline Scan roda sem baseline e **não** grava/envia o seed (warning + summary). Status novos: `scan_completed_without_baseline` / `scan_failed_without_baseline`.

## [1.3.2] - 2026-08-06

### Changed

- Logs dos groups (`::group::`) passam a exibir mensagens sucesso/falha com os valores gerados (ex.: ID de scan, platform type, status, nome de artefato, scan file, baseline), em vez de apenas dumps `chave=valor`.
- Repo Baseline (seed write-once): autor/committer `[BOT] Afrika-Veracode-Connect-Baseline` / `veracode.connect@afrikatech.com.br`; mensagem do commit `Baseline criado para a aplicação "<repo>" (<org>/<repo>)` (antes `baseline: seed <org>/<repo>`).

## [1.3.1] - 2026-08-05

### Changed

- Nome fixo do repositório de baseline alterado de `Veracode-Connect-Baseline-Repo` para `Afrika-Veracode-Connect-Baseline`. A org em `baseline_org` deve conter o repo `Afrika-Veracode-Connect-Baseline` (README, SECURITY e validações atualizados).

## [1.3.0] - 2026-08-03

### Added

- Novo provedor de baseline via repositório GitHub (`baseline_mode: 'repo'`), mutuamente exclusivo com Portal Afrika: sub-action `internal/repo-baseline-flow` (check → Pipeline Scan ± baseline → seed write-once); layout `{org-do-app}/{repo-do-app}/baseline.json` no repositório fixo `Veracode-Connect-Baseline-Repo` (a org em `baseline_org` deve conter esse repo); auth por GitHub App (`baseline_github_app_*`) com fallback PAT (`baseline_github_token`); validação antecipada: se o repo de baseline não existir ou o token não tiver acesso, o pipeline falha antes dos scans.
- Input `baseline_mode` (`none` | `portal_afrika` | `repo`, default `none`) e output `baseline_mode`.
- Exemplos `autopackager-with-repo-baseline*.yml` e `artifact-with-repo-baseline*.yml` (espelhando as combinações SCA/IaC/Upload do baseline Portal Afrika).

### Changed

- Renomeação Bantuu → **Portal Afrika**: inputs `portal_afrika_api_key` / `portal_afrika_base_url`, `baseline_mode: portal_afrika`, sub-action `internal/portal-afrika-baseline-flow` (URL default permanece `https://www.bantuu.io` temporariamente).
- Build-gate / job summary: exibe apenas módulos que rodaram (omite entradas `skipped`).
- Default de `baseline_mode` é `none` (Pipeline Scan sem provedor de baseline, a menos que você ative explicitamente).
- Dependências Veracode atualizadas para as últimas releases, todas pinadas por commit SHA: `veracode/Veracode-pipeline-scan-action` `v1.0.20` → `v1.0.23`; `veracode/veracode-sca` `v2.1.18` → `v2.1.19`; `veracode/container_iac_secrets_scanning` `v1.0.7` → `v1.0.8`; `veracode/uploadandscan-action` `v0.2.1` → `v0.2.2`; `veracode/veracode-flaws-to-issues` `v2.2.25` → `v2.2.26`.
- Veracode CLI (Auto Packager) `2.46.0` → `2.51.2`.
- Workflows e exemplos: actions externas (`checkout`, `upload-artifact`, `download-artifact`, `action-gh-release`) pinadas por commit SHA.
- README: seção dedicada ao Repo Baseline (`baseline_mode: 'repo'`) com permissões do GitHub App (Contents: Read and write), PAT (fine-grained/classic) e `GITHUB_TOKEN` do workflow.

### Removed

- Removido o input `enable_baseline`. Use só `baseline_mode` (`none` por default; setar `portal_afrika` ou `repo` para ativar baseline).
- Removido o input `baseline_repo_name` (nome do repo de baseline é fixo: `Veracode-Connect-Baseline-Repo`).
- Removido completamente o módulo de Business Unit (`internal/veracode-business-unit`), incluindo inputs (`enable_business_unit`, `enable_set_business_unit`, `veracode_business_unit`), outputs (`business_unit_name`, `business_unit_guid`, `set_business_unit_status`), validações, build-gate e o exemplo `autopackager-with-baseline-sca-iac-upload-bu.yml`.

## [1.2.0] - 2026-05-22

### Added

- Nova sub-action `internal/resolve-platform-type` para detectar GitHub.com vs GHES.
- Validação antecipada quando `create_issues: 'true'`: Issues habilitadas no repositório (`has_issues`) e permissão `issues: write` no workflow (falha antes dos scans, com mensagens orientativas).

### Changed

- Upload & Scan migrado de `veracode/veracode-uploadandscan-action` (Docker/Java CLI) para `veracode/uploadandscan-action` (Node.js). O perfil Veracode passa a receber `gitRepositoryUrl` (`{server_url}/{org/repo}`, sem sufixo `.git`) na criação automática do app (`createprofile: true`).
- `veracode_sandbox` com default vazio (auto): branch default do repositório → scan no app principal; demais branches → sandbox. Valores explícitos `'true'` / `'false'` continuam sobrescrevendo o auto.
- Logs padronizados com `::group::` / `::endgroup::` em todos os steps shell das sub-actions e do orquestrador, deixando a saída do GitHub Actions mais organizada e colapsável.
- SCA migrado de `curl` + `ci.sh` para `veracode/veracode-sca@v2.1.18` (`allow-dirty`, `recursive` e `update_advisor` ativos por padrão).
- Novo input `create_issues` (default `'false'`): SCA usa `create-issues` da action oficial; Pipeline Scan usa `veracode/veracode-flaws-to-issues` com `filtered_results.json` (a action de Pipeline Scan não possui `create-issues` nativo).
- Detecção de `platformType` (`CLOUD`/`ENTERPRISE`) centralizada em `internal/resolve-platform-type` e reutilizada em SCA, Pipeline Scan e Upload & Scan.

## [1.1.25] - 2026-03-24

### Changed

- Novo input opcional `artifact_suffix` adicionado às sub-actions `portal-afrika-baseline-flow`, `pipeline-only`, `veracode-sca` e `veracode-iac`. Quando vazio (uso standalone), o comportamento é idêntico ao anterior (nomes originais preservados).

### Fixed

- Corrigido erro `409 Conflict` ao fazer upload de artefatos em workflows com múltiplos jobs paralelos ou execuções sequenciais da action no mesmo workflow run (cenário monolito). Os nomes dos artefatos internos (`pipescan-results`, `sca-results`, `iac-results`) agora recebem um sufixo único gerado por execução (`{run_id}-{run_attempt}-{RANDOM}`), eliminando colisões de nome no GitHub Actions.
- Removidas mensagens de `::warning::` redundantes nos logs de resposta do Portal Afrika que duplicavam informações já exibidas nos steps de erro.

## [1.1.11] - 2026-02-25

### Changed

- Referências internas no `action.yml` alteradas de caminhos hardcoded com repo (`Afrika-Tecnologia/Veracode-Connect/internal/...@v1`) para caminhos relativos estritos (`./internal/...`). Isso garante que a versão exata sendo chamada por referência local seja usada, preservando a lógica exata de cada branch ou tag e reduzindo potenciais atrasos de sincronização de versão da branch `main`.
- Correções maciças de segurança: blindagem de `curl` via URL Encoding e `--data-binary`, Validação estrita de checksums e tamanho de script `ci.sh` do SCA, e proteção contra vazamento de `BU_GUID` e de Infra nos logs do Business Unit REST SDK.
- Melhorias profundas de robustez: refatoração da _Trava de Build_ (`build-gate`) que agora não trava o pipeline ao encontrar apenas "warnings"; Timeout (via `req.setTimeout` e cli config) de conexões demoradas garantindo fail-fast na esteira. E auto-packager otimizado ignorando pastas `.next/`, `node_modules/`, obj/ bin/ por default garantindo pacotes mais minimalistas no upload. .
- Padronização em Pt-BR em quase todos os outputs de consoles e logs, e simplificação dos códigos de erro retornados (`pipeline_status` / `iac_status`).

## [1.1.10] - 2026-02-23

### Added

- Extração do step final de validação para um novo internal action (`internal/build-gate`) para manter a padronização e modularidade.
- Cache de runner persistente (`actions/cache`) da ferramenta Veracode CLI no step iterativo do `auto-packager`.
- Adoção da action `TheDoctor0/zip-release` como substituto escalável para falhas intermitentes do zip em bash.
- Injeção de flags robustas de network nos curls do `veracode-sca` (`--connect-timeout 30 --max-time 120`, `--retry`).

### Changed

- Atualização da versão pinada da Veracode CLI no `auto-packager` de `3.4.0` para `2.46.0`.
- Remoção do `continue-on-error: true` de diversos actions substituídos por encadeamentos literais `if: (success() || failure())` na orquestração.
- Abstração completa e segura do longo script shell legível em `validate-inputs`, convertendo e encapsulando suas decisões operacionais em Node.js assíncrono padrão (`index.js`).
- Ajuste das credenciais e migração segura da Action de Upload & Scan para um fork versionado autêntico `veracode/uploadandscan-action` preso a chave originária (`540bce4`).

## [1.1.8] - 2026-02-23

### Added

- Novo input `fail_build` (default `'true'`): trava de build final que verifica se algum step falhou.
- Novo input `enable_business_unit` (lowercase, substitui `enable_Business_unit`; alias legado mantido).
- Novos outputs: `sca_status`, `iac_status`, `upload_scan_status`.
- Step final obrigatório "Trava de Build" com resumo visual de todos os resultados.
- Workflow CI de linting (`actionlint`) para validar sintaxe dos YAMLs e verificar exemplos vazios.

### Changed

- **Lógica baseline/pipescan**: `enable_baseline=true` roda o baseline flow independentemente de `enable_pipelinescan`; `enable_pipelinescan=true` + `enable_baseline=false` roda pipeline only.
- Auto-packager só é executado quando pipeline, upload ou baseline estão ativos (antes rodava sempre).
- `scan_file` só é obrigatório quando pipeline/upload/baseline estão ativos (permite usar apenas SCA + IaC).
- Todas as dependências externas pinadas por SHA de commit (supply-chain security).
- Refs internas de sub-actions alteradas de `@v1.1` para `@v1` (consistência com major version tag).
- Veracode CLI (Auto Packager) pinada na versão `3.4.0`.
- `::group::` adicionado em todas as sub-actions para logs organizados.
- `curl` para Portal Afrika agora usa `--connect-timeout 30 --max-time 120`.
- `set-business-unit.js`: HMAC auth regenerado dentro do loop de retry; paginação de BUs reduzida de 200 para 20 páginas; validação de vírgula removida (duplicada, feita no validate-inputs).
- `continue-on-error` adicionado no Upload & Scan e Baseline Flow (resultados verificados na trava de build final).
- Condições `always()` substituídas por verificações de outcome (evita steps desnecessários).
- Warning exibido quando auto-packager ativo mas `scan_file` fornecido.

### Fixed

- 26 exemplos vazios (0 bytes) preenchidos com workflows completos e funcionais.
- Auto Packager: adicionado flag `--trust` no `veracode package` para evitar prompt interativo ("Do you trust the authors?") que causava falha `EOF` no CI.

## [1.1.6] - 2026-02-19

### Added

- Novo input `veracode_policy_name` no Pipeline Scan, para usar uma política da Veracode como critério de quebra da esteira.

## [1.1.5] - 2026-02-19

### Added

- Adicionado input `veracode_appname` no Upload & Scan para permitir o uso de um nome de aplicação diferente do nome do repositório.

## [1.1.2] - 2026-02-10

### Fixed

- Atualizada a action `veracode-uploadandscan-action` para `@v1` (era `0.2.4`) para corrigir erro de build do Docker (`openjdk:latest` not found).
- Renomeado input `deleteincompletescan` para `deleteincomplete` (v1).

## [1.1.1] - 2026-02-10

### Fixed

- Corrigido erro de "File not found" ao utilizar a action em outros repositórios: referências locais (`./internal/...`) foram substituídas por caminhos absolutos do repositório (`Afrika-Tecnologia/Veracode-Connect/internal/...@v1.1`).

## [1.0.28] - 2026-02-10

### Fixed

- Corrigida a propagação do input `portal_afrika_base_url` que estava sendo sobrescrito pelo valor default na sub-action.

## [1.0.27] - 2026-02-10

### Changed

- Refatoração completa da estrutura da action: `action.yml` agora é uma orquestradora que chama sub-actions em `internal/`.
- Padronização de todas as mensagens de log e erro para Português (PT-BR).
- Melhoria na robustez: validação inicial de inputs obrigatórios condicionais.
- Melhoria na segurança: uso de variáveis de ambiente para secrets em vez de interpolação no shell.
- Melhoria no tratamento de erros: `policy_fail` agora é verificado corretamente mesmo com `continue-on-error`.
- Pinned version: `veracode-uploadandscan-action` fixado na versão `0.2.4` para estabilidade.
- Novo passo no fluxo de baseline: envio de resultados de scan com baseline para o endpoint de histórico do Portal Afrika.

## [1.0.26] - 2026-01-07

### Changed

- Remove comentários nos exemplos e simplifica o modulo de Business Unit para suportar apenas BU única (remove inputs/outputs legados de lista).

## [1.0.25] - 2026-01-07

### Changed

- Atualiza `README.md`, `SECURITY.md` e `LICENSE` para o novo nome do projeto e informações do mantenedor.
- Workflow de release: atualiza o nome do release para **Veracode Connect**.

## [1.0.24] - 2026-01-07

### Changed

- Renomeia a action para **Veracode Connect** e atualiza a documentação/exemplos para usar `Afrika-Tecnologia/Veracode-Connect@v1`.
- Atualiza a string de `version` usada no Upload & Scan.

## [1.0.23] - 2026-01-07

### Changed

- Auto Packager: corrige chamada da Veracode CLI adicionando `--source .` (e `--type directory`) no `veracode package`, evitando falha imediata por flag obrigatória ausente.

## [1.0.22] - 2026-01-07

### Changed

- Input de BU renomeado para `enable_Business_unit` (mantém compatibilidade com `enable_set_business_unit`).

## [1.0.20] - 2026-01-07

### Added

- Link opcional do application profile a uma Business Unit (BU) via REST (HMAC), executado após o Upload & Scan.
- Nota: a Veracode suporta apenas 1 BU por aplicação (se for informado mais de um valor, a action falha).

## [1.0.19] - 2026-01-07

### Added

- Publica artefatos com resultados no job: `sca-results`, `iac-results`, `pipescan-results`.

## [1.0.18] - 2026-01-07

### Added

- README com lista de exemplos por cenário e links clicáveis.
- Exemplos de workflows cobrindo combinações de SCA, IaC, Baseline Portal Afrika, Upload & Scan e uso de `scan_file` (artefato) ou Auto Packager.

## [1.0.17] - 2026-01-07

### Changed

- Logs: adiciona grupos no console (`::group::/::endgroup::`) para SCA, Auto Packager e Portal Afrika baseline (check/upload).
- Auto Packager: fallback do `zip` fica em modo quiet para reduzir poluição no log.

## [1.0.14] - 2026-01-07

### Changed

- Upload & Scan: define `deleteincompletescan=2` para deletar scans incompletos independentemente do estado.

## [1.0.13] - 2026-01-07

### Changed

- SCA/IaC: imprime no console (no fim do job) o tail de `veracode_sca.log` e `veracode_iac.log` para facilitar debug.

## [1.0.7] - 2026-01-07

### Changed

- Upload & Scan passa a usar sempre `repository_full_name` (org/repo) como `appname` (remove o input `veracode_appname`).
- Upload & Scan não aguarda conclusão do scan (fixo em `scantimeout=0`) e deixa de configurar `scanpollinginterval`/`maxretrycount`.
- Nome do sandbox do Upload & Scan passa a ser `{branch}-{org-repo}` (sanitizado) quando `veracode_sandbox='true'`.
- README refeito com lista completa de inputs/outputs, regras de obrigatoriedade e detalhes do Upload & Scan.
- Adicionados exemplos cobrindo mais combinações (baseline, upload-scan, pipeline desativado, SCA, IaC, fail_on_severity).

## [1.0.6] - 2026-01-06

### Added

- O endpoint do Veracode SCA passa a ser `https://sca-downloads.veracode.com/ci.sh` (em vez do endpoint legado).
- Novo input `scantimeout` no Upload & Scan, com default `0`, permitindo disparar o scan sem aguardar a conclusão para não prolongar a pipeline.
- O `veracode_appname` do Upload & Scan passa a seguir o `repository_full_name` resolvido por `internal/resolve-repo` quando o input não e informado explicitamente.

## [1.0.5] - 2026-01-06

### Added

- Adicionado input `enable_baseline` para ativar/desativar o uso do baseline do Portal Afrika.
- Modularização da Action em sub-actions internas (`internal/resolve-repo`, `internal/portal-afrika-baseline-flow`, `internal/pipeline-only`, `internal/auto-packager`).
- Suporte ao Veracode Auto Packager via `enable_auto_packager`.
- Adicionado suporte opcional a SCA (`enable_sca`, `veracode_sca_token`) e IaC (`enable_iac`).
- Adicionado suporte opcional a Upload & Scan (`enable_upload_scan`, `veracode_sandbox`).
- Atualização do README e exemplos para refletir os novos fluxos.

## [1.0.4] - 2025-12-18

### Added

- A URL base do Portal Afrika passa a ser `https://www.bantuu.io`.
- README com seção de créditos para o mantenedor.

## [1.0.2] - 2025-12-12

### Changed

- Melhorias de documentação no `README.md` (exemplo de uso dos outputs, notas e limitações).
- Ajustes de ortografia e acentuação nos textos em português.

## [1.0.1] - 2025-12-12

### Added

- Workflow automático de release (`.github/workflows/release.yml`).
- O workflow de exemplo passa para `examples/veracode-portal_afrika-example.yml`.
- Novos arquivos `SECURITY.md` e `CHANGELOG.md`.

## [1.0.0] - 2025-12-12

### Added

- Versão inicial da Action Veracode Connect.
- Integração com Veracode Pipeline Scan.
- Consulta e criação de baseline no Portal Afrika a partir do `results.json`.
