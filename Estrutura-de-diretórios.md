`─ root : Diretório raiz do servidor.`
     `├ artifacts : Diretório destinado aos artefatos.`
     `│`
     `├ (Arquivos de configuração)`
     `│`
     `└ resources`
              `├ [Addons] : Diretório destinado a arquivos do tipo add-ons, como mapas, veículos, roupas, etc...`
              `│`
              `├ [Essentials] : Diretório destinado a módulos essenciais do servidor`
              `│       ├ [Database] : Diretório destinado a módulos de Banco de Dados`
              `│       │`
              `│       ├ [System] : Diretório destinado a módulos do sistema, como declaração de eventos, etc...`
              `│       │`
              `│       ├ [Utilities] : Diretório destinado a utilitários como chat, voIP, etc...`
              `│       │`
              `│       └ vrp : Módulo base do framework vRP.`
              `│`
              `├ [Jobs] : Diretório destinado a módulos de trabalhos.`
              `│`
              `├ [Scripts] : Diretório destinado aos scripts presentes no servidor.`
              `│`
              `└ [Smartphone] : Diretório destinado ao smartphone, dependências, e expansões.`


`─ resources : Os resources devem seguir a seguinte estrutura`
         `│`
         `├ client-side: Uso de funções e métodos processados pelo cliente.`
         `│       └ config : subdiretório destinado a variáveis de configuração do cliente.`
         `│`
         `├ metas: Arquivos do tipo .meta`
         `│   `
         `├ server-side: Uso de funções e métodos processados pelo servidor.`
         `│       └ config : subdiretório destinado a variáveis de configuração do servidor.`
         `│   `
         `├ shared : Declaração de variáveis compartilhadas entre cliente e servidor.`
         `│   `
         `├ stream : Apenas quando houver arquivos do tipo stream.`
         `│   `
         `└ web-side`
                 `├ html : subdiretório html (apenas quando existir mais de um arquivo de formatação html)`
                 `│   `
                 `├ css : subdiretório css (apenas quando existir mais de um arquivo de formatação css)`
                 `│   └ main.css : Padrão`
                 `│   `
                 `├ js : subdiretório js (apenas quando existir mais de um script em Javascript)`
                 `│ └ jquery.js : Padrão.`
                 `│   `
                 `└ index.html : Padrão.`