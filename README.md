# PhotoStudio Local

Estúdio desktop de criação de imagens por IA para Windows, com processamento local, biblioteca de referências, galeria, tradução opcional de prompts e atualizações pelo GitHub.

Este repositório é o canal público de distribuição: **releases, executáveis, documentação e avisos de atualização**. O código-fonte de desenvolvimento é mantido separadamente. As imagens, referências, prompts, históricos, credenciais e pesos dos usuários não fazem parte dos arquivos publicados.

## Download e instalação

1. Abra [Releases oficiais](https://github.com/vhdepaula062-ai/PhotoStudio-Local/releases) e escolha a versão para Windows x64.
2. Baixe o ZIP da release e seu arquivo SHA-256. Confira se o hash SHA-256 do ZIP corresponde ao publicado. No Windows, o PowerShell oferece o comando de verificação `Get-FileHash -Algorithm SHA256`.
3. Extraia **a pasta inteira** em um disco com espaço disponível. Execute `PhotoStudio-Local.exe` sem separar a pasta `_internal` ou o helper de atualização. O aplicativo abre em uma janela desktop própria, usando Microsoft Edge WebView2.
4. Se o WebView2 não estiver instalado, disponibilize o [runtime oficial da Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).
5. Na primeira execução, o aplicativo cria as pastas locais e o arquivo de configuração. O pacote não contém modelos de IA.

> As releases experimentais destinam-se a testes. Confira a versão, os requisitos de memória e as notas de cada release.

## Configuração dos modelos de imagem

O motor recomendado é FLUX.2 Klein 4B. Para executar localmente, obtenha o runtime CPU x64 compatível do [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp/releases), extraia-o na pasta `runtime` e baixe os três arquivos oficiais/compatíveis abaixo para a pasta `models`:

| Componente | Arquivo |
|---|---|
| [FLUX.2 Klein 4B quantizado](https://huggingface.co/leejet/FLUX.2-klein-4B-GGUF) | `flux-2-klein-4b-Q4_0.gguf` |
| [Qwen3-4B GGUF](https://huggingface.co/unsloth/Qwen3-4B-GGUF) | `Qwen3-4B-Q4_K_M.gguf` |
| [VAE FLUX.2](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B) | `flux2-vae.safetensors` |

Espaço dos três arquivos: aproximadamente 5,3 GB. Consulte o manifesto de hashes incluído no pacote e a [documentação FLUX.2 do runtime](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/flux2.md). Arquivos existentes em outro disco podem ser apontados na configuração local `studio-config.json`, sem duplicar pesos. Depois, abra **Motor & modelos → Verificar motor**.

Com a versão e o hardware adequados, o Studio também pode utilizar modelos compatíveis FLUX.1 Schnell, SDXL e SD 1.5 configurados pelo usuário. A tradução PT → EN é opcional, utiliza um runtime e modelo de linguagem locais compatíveis, e preserva o prompt original na interface. Consulte as instruções locais de cada release para os componentes opcionais.

## Atualizações

A partir da versão que disponibiliza o atualizador interno, abra **Início → Verificar atualizações**. O Studio consulta somente as releases oficiais deste projeto, verifica a integridade do pacote e pede confirmação antes de aplicar uma atualização. A atualização substitui os arquivos do aplicativo na instalação existente, preservando modelos, imagens e configurações locais. Não encerra outros aplicativos.

Instalações anteriores sem o atualizador exigem a extração da primeira distribuição compatível, preservando os dados da instalação anterior.

## Limites e privacidade

- Geração de imagens em CPU pode levar vários minutos, dependendo da memória, resolução, modelo e hardware. O Studio aguarda recursos adequados e protege a estabilidade do computador.
- Os perfis e as fotografias de referência orientam a aparência, mas não garantem identidade visual perfeita em novas poses.
- A tradução local busca preservar o significado; revise a prévia em inglês caso necessário.
- A importação Telegram é opcional e exige o pareamento explícito de um bot autorizado. Não é necessário conectar uma conta pessoal.
- Use apenas referências e conteúdos que você tem autorização para processar. Respeite direitos de terceiros e regras dos modelos usados.
- Licenças e atribuições de bibliotecas e recursos de terceiros acompanham cada distribuição. Os modelos e runtimes externos possuem condições próprias.

## Comunidade

Entre na [comunidade BYET no Discord](https://discord.gg/9hFHU5vDxD) para suporte, feedback e novidades.

Consulte [as releases](https://github.com/vhdepaula062-ai/PhotoStudio-Local/releases) para downloads e histórico das versões publicadas.
