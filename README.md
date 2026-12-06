<div align="center">

# Hoog Bier · Site oficial

Site da cervejaria artesanal Hoog Bier, de Contagem (MG), com catálogo, pedidos pelo WhatsApp e chopp para eventos.

**[Ver o site no ar](https://hoog-bier-site.vercel.app)**

![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-3-0AE448?logo=greensock&logoColor=white)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)

</div>

<br>

<img src="docs/inicio-desktop.png" alt="Página inicial do site no computador">

## Sobre

Site feito para um cliente real, a Hoog Bier, cervejaria artesanal de chopp puro malte. O objetivo é mostrar as cervejas com um visual escuro e dourado, à altura do produto, e levar o visitante a fazer o pedido ou contratar o chopp para o evento pelo WhatsApp.

## O que o site tem

- Catálogo com os sete estilos da casa, com ficha de cada cerveja (teor alcoólico, IBU, temperatura de serviço)
- Montagem do pedido em um carrinho, que é enviado pronto para o WhatsApp
- Quiz de 3 perguntas que indica a cerveja ideal
- Calculadora de chopp que diz quantos litros e barris pedir para a festa
- Agenda de eventos e pontos de venda vindos de planilhas do Google, que o cliente atualiza sem precisar mexer no site
- Seções sobre o processo artesanal, harmonização, a fábrica, perguntas frequentes e o Clube Hoog VIP
- Verificação de idade na entrada e aviso de cookies
- Animações ao rolar a página com GSAP e rolagem suave com Lenis, desligadas para quem pede menos movimento no sistema
- Layout responsivo, pensado primeiro para o celular
- Página pré-renderizada no build, com título, descrição e dados estruturados para aparecer bem no Google

## Capturas

<table>
  <tr>
    <td align="center" width="68%"><img src="docs/catalogo.png" alt="Catálogo de cervejas"><br><sub>Catálogo de cervejas</sub></td>
    <td align="center" width="32%"><img src="docs/inicio-celular.png" alt="Página inicial no celular"><br><sub>No celular</sub></td>
  </tr>
</table>

## Tecnologias

| Parte | Tecnologias |
| :--- | :--- |
| Interface | React 19, Tailwind CSS 3 |
| Animações | GSAP 3, Lenis |
| Build | Vite 7, com pré-renderização |
| Conteúdo | Google Sheets |
| Hospedagem | Vercel |

## Como rodar

Pré-requisito: Node.js 20 ou mais novo.

```bash
npm install
npm run dev
```

O site abre em `http://localhost:5173`. Para gerar a versão de produção, use `npm run build`.

## Autor

Desenvolvido por **Raphael Yankous** · [Portfólio](https://www.yankousdevweb.com.br/) · [LinkedIn](https://www.linkedin.com/in/raphael-yankous-machado-clemente-7bb750191/)
