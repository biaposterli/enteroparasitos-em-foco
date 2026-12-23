# Enteroparasitos em Foco

Site didático de parasitologia humana para a graduação, com foco nos parasitos intestinais. Reúne oito módulos (fundamentos, protozoários, nematoides, cestódeos, esquistossomose, diagnóstico laboratorial, imunologia e epidemiologia), uma bancada de exame parasitológico de fezes (EPF) e o Laminário, um microscópio virtual com as 22 lâminas do site e a explicação de cada parasito.

Realização: LaPaHV (Laboratório de Parasitologia Humana e Veterinária) · UFRN.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O site inteiro (texto, estilos, scripts e logos embutidos) |
| `favicon.svg` | Ícone da aba do navegador |
| `manifest.webmanifest` | Dados do aplicativo instalável (nome, cores, ícones) |
| `sw.js` | Guarda o site no aparelho para abrir sem internet depois da primeira visita |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Ícones do aplicativo na tela inicial |
| `_headers` | Cabeçalhos de segurança e de cache usados pelo Cloudflare Pages |
| `.gitignore` | Arquivos do sistema que o Git deve ignorar |

O site não precisa de compilação nem de servidor. As fontes vêm do Google Fonts; sem internet, o navegador usa fontes do sistema.

## Publicar no Cloudflare Pages a partir do GitHub

1. Crie um repositório no GitHub (por exemplo, `enteroparasitos-em-foco`) e envie estes arquivos para a raiz dele.
2. No painel do Cloudflare: **Workers & Pages → Criar → Pages → Conectar ao Git** e escolha o repositório.
3. Em **Configurações de build**: predefinição de framework **Nenhuma**, comando de build **vazio**, diretório de saída `/`.
4. Clique em **Salvar e implantar**. O endereço fica no formato `https://<nome-do-projeto>.pages.dev`.

Cada novo commit na branch principal publica a atualização automaticamente.

## Usar como aplicativo

O site funciona como app: barra lateral com os módulos e o laboratório, painel com o progresso de quem estuda e navegação rolável no celular. Depois da primeira visita, abre também sem internet.

Na primeira visita, um aviso no canto da tela convida a instalar o app (aparece uma vez e não volta depois de fechado; não aparece quando o site já está aberto como app). O guia **Como instalar o app** traz o passo a passo para Android, iPhone/iPad e computador, abre já na aba do aparelho de quem acessa e fica sempre à mão em três lugares: botão **Instalar** na barra do topo, botão **Instalar o app** na barra lateral e link no rodapé. No Chrome e no Edge, o guia mostra também o botão **Instalar agora**, que instala com um toque.

- Android (Chrome): menu ⋮ → **Instalar app** (ou **Adicionar à tela inicial**).
- iPhone/iPad (Safari): Compartilhar → **Adicionar à Tela de Início**. O app instalado guarda o progresso separado do Safari.
- Computador: ícone de instalar na barra de endereço (Chrome/Edge) ou **Arquivo → Adicionar ao Dock** (Safari no Mac).

## Observações

- Previsões e progresso dos alunos ficam salvos só no navegador de cada um (localStorage); nada é enviado a servidores.
- No Laminário, o botão **⛶ Tela cheia** (ou a tecla F) mostra só a lâmina e os controles dela; **ESC** sai.
- Cada atividade tem o botão **Restaurar respostas**, e cada módulo tem **Restaurar o módulo** no fim do sumário (na Bancada, **Recomeçar a bancada**). O botão pede um segundo toque para confirmar e apaga também a previsão e a revisão salvas daquele módulo. As anotações do Laminário não são apagadas.
- Casos clínicos são fictícios. Tratamentos aparecem apenas em nível didático, sem doses.
- Ilustrações são esquemas originais, desenhados por código (SVG) a partir das medidas de referência; simuladores são modelos didáticos.
- Morfologia e medidas das formas parasitárias foram conferidas no DPDx (CDC) em 22 dez. 2026. Edições e páginas dos livros seguem marcadas para conferência.
- As animações da bancada e dos ciclos respeitam a opção “reduzir movimento” do aparelho.
