# Security Policy

## Supported Versions

Esta Action segue versionamento semântico. Em geral, apenas a última versão `v1.x.x` está ativa e recebe correções.

Versões suportadas:

- `v1.9.4`, com os aliases `v1.9` e `v1` apontando para o mesmo commit de release, filho do merge na `main`.

A versão `v1.9.4` deixa o `ensure-runtime` instalar o Node.js e o `jq` no `$RUNNER_TEMP`, sem `sudo`; o package manager só é chamado com `sudo` quando o runner não roda como root. O fluxo `portal_afrika` deixa de executar `python3`. Credenciais, permissões, dados gravados e destinos de rede não mudam: o Node.js continua vindo de `nodejs.org` e o `jq` do release oficial no GitHub.

A partir da versão `v1.9.3`, fixar uma versão (`@v1.9.3`) ou o SHA da tag congela todo o código executado: o commit de release troca as chamadas `Afrika-Tecnologia/Veracode-Connect/internal/<modulo>@v1` por `@v1.9.3`, e a única diferença dele para a `main` são essas refs. Até a `v1.9.2`, as sub-actions resolviam pela tag móvel `v1` e mudavam a cada release, mesmo para quem fixava uma versão ou um SHA. A versão não muda credenciais, permissões, dados gravados nem acessos de rede.

A versão `v1.9.2` faz `enable_pipelinescan: 'false'` desligar o Pipeline Scan também nos modos `repo` e `portal_afrika`. Com a flag desligada, a action não baixa o Pipeline Scan, não consulta nem grava o `baseline.json` do Pipeline Scan, não chama o Portal Afrika e deixa de exigir `portal_afrika_api_key`. O acesso ao repositório de baseline continua sendo usado pelos baselines SCA e IaC/Secrets e pelas regras IaC centralizadas, com as mesmas credenciais e permissões.

A versão `v1.9.0` adiciona baselines IaC/Secrets (`enable_iac_baseline`) e SCA (`enable_sca_baseline`) no modo `repo`. Os arquivos `iac-baseline.json` e `sca-baseline.json` são gravados uma única vez no repositório de baseline e nunca sobrescritos; a gravação confirma de novo que o arquivo não existe antes de cada tentativa. O baseline guarda apenas identificadores, hashes e campos de exibição: o trecho (`Code`) e o valor (`Match`) dos secrets nunca são gravados nem publicados. `fail_on_severity` passa a aceitar só severidades conhecidas e é repassado entre aspas ao Pipeline Scan oficial, o que corrige a quebra do comando e impede a injeção de argumentos de shell por esse input. `fail_on_cve` passa a bloquear também com `create_issues: false`: a action oficial do SCA roda com `sca_fix_enabled: true` para gerar `scaResults.json`; sem `pr_number`, a etapa de correção dessa action não é executada e nenhuma credencial adicional é usada.

A versão `v1.8.2` reduz downloads externos. A Veracode CLI, o Pipeline Scan e o agente SCA são baixados uma única vez, guardados no `actions/cache` do próprio repositório e servidos às actions oficiais por um shim de `curl` que responde apenas às URLs dessas ferramentas e repassa as demais ao `curl` real. A CLI é aceita somente se o sha256 do pacote e do binário corresponder ao pinado em `internal/toolchain/tools.json`, inclusive quando vem do cache. As ferramentas ficam em `$RUNNER_TEMP`, fora do workspace analisado. `tools_mirror_url` e `maven_mirror_url` aceitam apenas `https`. O `settings.xml` gerado para o mirror Maven tem permissão `600`, nunca sobrescreve um arquivo existente, não entra no cache e é removido ao final; use secrets para `maven_mirror_password`. Desative com `enable_tools_cache: 'false'` e `cache_dependencies: 'false'`.

A versão `v1.8.1` adiciona `bypass`. Com `bypass: 'true'`, a action não bloqueia o job, mesmo com `policy_fail` e `fail_build` habilitados; os achados continuam visíveis. O Upload & Scan habilitado é enviado para a sandbox chamada `bypass`.

A versão `v1.8.0` adiciona `fail_on_cve`. CVEs informados marcam o SCA como falha e bloqueiam ao final quando `policy_fail` e `fail_build` estão habilitados. `bypass: 'true'` preserva o job também nesse caso.

A versão `v1.7.3` mantém as correções da `v1.7.1` e da `v1.7.2`, sinaliza scans indisponíveis como warning sem bloquear por ausência de resultados e preserva o bloqueio final das violações confirmadas. O link de acesso do summary e do comentário do PR é definido por `veracode_url`; apenas URLs HTTP/HTTPS são renderizadas, com fallback para o login padrão.

A versão `v1.7.2` preserva a correção da `v1.7.1` e consolida os resultados das chamadas do Connect no mesmo job. Os bloqueantes SAST exibidos são os findings selecionados pelo Pipeline Scan após os filtros de política e baseline, sem promover findings fora da política a bloqueantes. Status e detalhes de outros jobs, execuções, tentativas e workspaces não são reutilizados.

A versão `v1.7.1` corrige a classificação de reprovações da política IaC: a chamada do avaliador em `v1.7.0` podia retornar `error` e preservar o job mesmo com bloqueio habilitado. Atualize referências fixadas em `v1.7.0` para receber a correção. A correção permanece nas versões seguintes.

## Bloqueio por resultados dos scans

Com `policy_fail: 'true'` e `fail_build: 'true'`, findings confirmados de policy/baseline do Pipeline Scan, reprovação da política IaC ou falha reportada pelo SCA com resultado de análise bloqueiam o job somente no último step. Os scans habilitados continuam e o Resumo Final é publicado antes do bloqueio, com os resultados reprovados em vermelho. Com qualquer um desses inputs desabilitado, os resultados continuam visíveis, sem bloqueio por esta action. Com `bypass: 'true'`, a action também não bloqueia o job, mesmo com `policy_fail` e `fail_build` habilitados; os achados continuam visíveis. Nesse modo, o Upload & Scan habilitado é enviado para a sandbox chamada `bypass`.

Com `enable_iac_baseline` ou `enable_sca_baseline`, só os findings novos (ausentes do baseline) que afetam a política bloqueiam; enquanto o baseline não existir, a política IaC/SCA não bloqueia. `fail_on_cve` continua bloqueando qualquer CVE listado, inclusive do backlog. Com baseline SCA, `breakBuildOnPolicyFindings` não é repassado à action oficial, porque ela avalia todas as vulnerabilidades.

Quando `baseline_mode` é `repo` ou `portal_afrika`, o bloqueio do Pipeline exige que um baseline registrado tenha sido utilizado no scan. A execução inicial sem baseline preserva os findings e pode criar o baseline na branch padrão ou em PR destinado à `default_branch` do repositório analisado, mas não bloqueia por política; essa gravação só afeta scans posteriores. Em PRs, o baseline pode ser gravado antes do merge. SCA/IaC e o Pipeline sem provedor de baseline continuam com suas decisões independentes.

No SCA, `policy_fail` controla `breakBuildOnPolicyFindings`. A ausência de resultado reconhecível com bibliotecas analisadas gera `warning`, sem bloqueio; artefatos SCA anteriores são removidos antes do scan. Com resultado de análise, a falha oficial continua bloqueante quando ambos os inputs estão habilitados. A action oficial não distingue reprovação de política de erro técnico nesse caso. A política SCA deve ser atribuída ao workspace na Veracode. A action oficial não aceita seleção de política por nome; para compartilhar a política do Pipeline Scan, atribua a mesma política ao workspace do token SCA.

Scans sem resultado, erros técnicos de execução/avaliação IaC e falhas de Upload & Scan aparecem como `⚠️ Warning` no Resumo Final e não bloqueiam isoladamente. Violações confirmadas em outros scans continuam bloqueantes. Arquivos de resultado anteriores do Pipeline são removidos antes do scan para evitar bloqueio por findings de outra execução.

## Baseline via repositório (GitHub App)

Para `baseline_mode: repo`, a org em `baseline_org` **deve** conter o repositório de store (`baseline_repo_name`, default `Afrika-Veracode-Connect-Baseline`). Use GitHub App (`Contents: Read and write`) ou PAT com acesso a esse repo. O mesmo acesso grava `baseline.json`, `iac-baseline.json` e `sca-baseline.json` em `<org>/<repo>/`; restrinja quem pode escrever nesse repositório, porque apagar um desses arquivos faz o próximo scan elegível gravar um baseline novo.

Com `enable_iac_configs: 'true'`, a action também usa esse acesso para baixar o `veracode.yml` da raiz do repositório de baseline para a raiz do workspace analisado. Para somente ler essa configuração, `Contents: Read` é suficiente; o fluxo Repo Baseline que atualiza arquivos continua exigindo escrita. Mantenha as credenciais em secrets do GitHub e revise as regras centralizadas antes de publicá-las no baseline.

## Reportando vulnerabilidades

Se você encontrar uma vulnerabilidade ou comportamento de segurança inesperado relacionado à Action **Veracode Connect**:

- Não abra uma issue pública com detalhes sensíveis.
- Use o fluxo de **GitHub Security Advisories** no repositório ou entre em contato de forma privada com os mantenedores do projeto.

Inclua, se possível:

- Passo a passo para reproduzir o problema;
- Logs/trechos de saída relevantes (sem segredos);
- Versão da Action (`v1`, `v1.0.0`, etc.);
- Qualquer contexto adicional (tipo de repositório, linguagem, etc.).

Os mantenedores avaliarão o relato, responderão assim que possível e, se necessário, publicarão uma correção e um release com as devidas notas.
