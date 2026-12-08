# Site – Psicóloga Clínica (TCC)

Site estático (HTML + CSS, sem dependências). Basta abrir `index.html` ou publicar a pasta em qualquer hospedagem estática (GitHub Pages, Netlify etc.).

## O que personalizar

Procure no `index.html` pelos marcadores entre colchetes e pelos valores provisórios:

| Item | Onde | Valor provisório |
|---|---|---|
| Nome | título, topo, rodapé | `[Nome da Psicóloga]` |
| CRP | apresentação e rodapé | `CRP 00/00000` |
| WhatsApp | 3 links `wa.me` + número exibido | `5500000000000` / `(00) 00000-0000` |
| Instagram | 2 links + nome exibido | `seuperfil` |
| Endereços e horários | seção "Atendimento" | `[Rua, número, sala]` etc. |
| Formação | seção "Sobre mim" | `[Instituição]` |

**WhatsApp:** use o número só com dígitos, com código do país e DDD, ex.: `5511987654321`.

## Foto

Coloque a foto de rosto em `img/foto.jpg` (quadrada, de preferência ≥ 500×500 px) e troque `img/foto.svg` por `img/foto.jpg` no `index.html`. O recorte circular é feito pelo CSS.
