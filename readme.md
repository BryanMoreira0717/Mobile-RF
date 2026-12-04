<img src="./.github/readme/hero.svg" width="100%" alt="Ficha de corte 001. O fim de um ciclo. O começo de outro. Reaproveita Franca."/>

<div align="center">

**Franca faz sapato há mais de um século. E toda sola cortada deixa um retalho para trás.**<br/>
O Reaproveita Franca leva esse retalho da fábrica até as mãos de quem cria.

<sub>TCC · Desenvolvimento de Sistemas · SENAI Franca-SP · 2026</sub>

<b>[ MOBILE ]</b> &nbsp;&nbsp;·&nbsp;&nbsp; <a href="https://github.com/leonardoA-Silva/FrontEnd-RF">WEB</a> &nbsp;&nbsp;·&nbsp;&nbsp; <a href="https://github.com/ViniciusPeroni/backend-RF">API</a>

</div>

<a href="https://github.com/BryanMoreira0717/Mobile-RF/releases/latest/download/ReaproveitaFranca.apk"><img src="./.github/readme/install.svg" width="100%" alt="Baixar o app Reaproveita Franca para Android (APK, última versão)"/></a>

<div align="center">
<sub>
<a href="https://github.com/BryanMoreira0717/Mobile-RF/releases/latest/download/ReaproveitaFranca.apk"><b>Baixar APK</b></a> &nbsp;·&nbsp;
<a href="https://github.com/BryanMoreira0717/Mobile-RF/releases">todas as versões</a> &nbsp;·&nbsp;
no Android, permita instalar de fonte desconhecida se ele pedir
</sub>
</div>

<img src="./.github/readme/stitch.svg" width="100%" alt=""/>

## № 01 — O retalho

> Couro, EVA, nobuck, tecido, borracha. O que sobra no polo calçadista vai para o aterro, enquanto artesãos, cooperativas e escolas a poucos quilômetros procuram exatamente esse material.

A plataforma costura as duas pontas: **a empresa anuncia a sobra** (venda ou doação), **quem transforma reserva**, a negociação inteira acontece dentro do app e **cada pedido finalizado vira número de impacto**.

<img src="./.github/readme/flow.svg" width="100%" alt="Anuncia, reserva, aceita, paga, conversa, impacto"/>

## № 02 — Quem calça

<table>
<tr>
<td width="33%" valign="top">

<sub><code>PERFIL A</code></sub>
### Empresa
*quem gera a sobra*

- Cadastro com CNPJ
- Publica com foto, categoria, peso e estado
- Aceita ou recusa cada reserva
- Perfil público com avaliações
- Painel de vendas e impacto

</td>
<td width="33%" valign="top">

<sub><code>PERFIL B</code></sub>
### Comprador / Artesão
*quem dá o próximo ciclo*

- Entra com CPF ou Google
- Marketplace com filtros
- Mapa das empresas de Franca
- Pix ou cartão via Mercado Pago
- Conversa e finaliza pelo chat

</td>
<td width="33%" valign="top">

<sub><code>PERFIL C</code></sub>
### Admin
*quem cuida da rede*

- Usuários e anúncios
- Disputas entre as partes
- Logs de auditoria
- Impacto consolidado da rede

</td>
</tr>
</table>

## № 03 — O que sobra, conta

O impacto não fica no rodapé: é uma tela inteira. Cada pedido finalizado registra **kg reaproveitados**, **CO₂ evitado** e **água poupada**, traduzidos para coisas que a gente sente.

<img src="./.github/readme/impact.svg" width="100%" alt="22 kg de CO2 evitados equivalem a uma árvore por um ano; 135 litros equivalem a um banho de 15 minutos"/>

## № 04 — O molde

Três repositórios independentes, cada um com dono e dependências próprias. Não é monorepo: é uma costura.

<img src="./.github/readme/arch.svg" width="100%" alt="Mobile e Web falam com a API por REST e Socket.IO; a API usa MySQL, Mercado Pago, Brevo e push"/>

| Peça | Repositório | Função |
|---|---|---|
| **Mobile** ← você está aqui | [Mobile-RF](https://github.com/BryanMoreira0717/Mobile-RF) | App Android e iOS (Expo · React Native) |
| **Web** | [FrontEnd-RF](https://github.com/leonardoA-Silva/FrontEnd-RF) | Site (React · Vite · TypeScript) |
| **API** | [backend-RF](https://github.com/ViniciusPeroni/backend-RF) | API, banco, pagamentos e chat (Node · Express · MySQL) |

## № 05 — A paleta

Papel quente, verde floresta e âmbar só no detalhe. O mesmo couro no site e no app.

| | Hex | Onde aparece |
|---|---|---|
| ![](https://placehold.co/18x18/FAF9F5/FAF9F5.png) | `#FAF9F5` | o papel |
| ![](https://placehold.co/18x18/0F3D2E/0F3D2E.png) | `#0F3D2E` | verde floresta: títulos, botões, navegação |
| ![](https://placehold.co/18x18/1B4B3A/1B4B3A.png) | `#1B4B3A` | ícones e destaques |
| ![](https://placehold.co/18x18/EEF1E8/EEF1E8.png) | `#EEF1E8` | chips e seleção |
| ![](https://placehold.co/18x18/D97706/D97706.png) | `#D97706` | o ponto do *reaproveita.* |

## № 06 — Próxima coleção

- [ ] Indicadores **ESG** para as empresas
- [ ] Logística integrada com transportadoras
- [ ] Dashboard ambiental inteligente
- [ ] Integração com **ERPs**

<img src="./.github/readme/stitch.svg" width="100%" alt=""/>

## № 07 — Esta peça: Mobile

<img src="./.github/readme/label.svg" width="100%" alt="Etiqueta da stack do Mobile"/>

App nativo para **Android e iOS** feito com Expo. É onde a empresa fotografa e anuncia a sobra e o artesão encontra, reserva, paga e conversa.

### O que tem aqui

| Funcionalidade | Por trás |
|---|---|
| Marketplace (venda **ou** doação) com filtros | REST |
| Mapa das empresas com zoom e gestos | `react-native-maps` |
| Anúncio com foto da câmera ou galeria | `expo-image-picker` |
| Reservas: a empresa aceita ou recusa | notificações da API |
| Pix, cartão e cartões salvos | tokenização no Mercado Pago |
| Chat em tempo real e finalizar pedido pelo chat | `socket.io-client` |
| Central de impacto para os três perfis | `ImpactScreen` |
| Notificações push | `expo-notifications` |
| Temas claro, escuro e **retrô** | `src/theme/colors.js` |

## № 08 — Como rodar o Mobile

> **Só quer usar o app?** Baixe o [APK da última versão](https://github.com/BryanMoreira0717/Mobile-RF/releases/latest/download/ReaproveitaFranca.apk) e instale no Android. O resto desta seção é para quem vai mexer no código.

**Precisa de:** Node.js LTS e o app **Expo Go** no celular (ou um emulador Android/iOS).

```bash
git clone https://github.com/BryanMoreira0717/Mobile-RF.git
cd Mobile-RF
npm install
npx expo start        # escaneie o QR code com o Expo Go
```

| Comando | Abre em |
|---|---|
| `npm run android` | emulador ou aparelho Android |
| `npm run ios` | simulador ou aparelho iOS |
| `npm run web` | navegador |

**Qual API o app usa?** Por padrão, a API publicada no Railway (`BASE_URL` em [`src/services/axios.js`](src/services/axios.js)). Para testar com a API rodando na sua máquina, troque o `BASE_URL` pelo IP local do computador (ex.: `http://192.168.0.10:5000/api/reaproveitafranca`). `localhost` não funciona no celular.

> O login com Google usa módulo nativo: para testá-lo, gere um *development build* com `eas build` (perfis em [`eas.json`](eas.json)).

### Onde fica cada coisa

```text
Mobile-RF/
├── App.js              rotas (telas carregadas sob demanda, já com o tema aplicado)
├── app.json            nome, ícones, splash e plugins do Expo
├── eas.json            perfis de build
└── src/
    ├── pages/          40 telas: login, cadastro, marketplace, mapa, materiais,
    │                   pagamento, reservas, chat, impacto, admin…
    ├── components/     Brand, NavBar, AppAlert, GoogleButton, MercadoPagoCard
    ├── services/       axios (API), socket (chat), google, promoções
    ├── contexts/       cadastro de empresa em etapas
    └── theme/          cores (claro · escuro · retrô) e fontes
```

<img src="./.github/readme/stitch.svg" width="100%" alt=""/>

<div align="center">

<sub><code>EQUIPE DE PRODUÇÃO</code></sub><br/>
Bryan Moreira · Vinícius Peroni · Leonardo Alves da Silva · Rafael Mendes Neves · Pedro Tavares · Keliyah Cristine

<br/>

**reaproveita. FRANCA** · licença MIT, veja o [LICENSE](./LICENSE)

*O futuro não se descarta.*

</div>
