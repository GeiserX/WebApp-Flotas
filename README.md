<p align="center">
  <img src="docs/images/banner.svg" alt="WebApp-Flotas" width="900"/>
</p>

<h1 align="center">WebApp-Flotas</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/GeiserX/WebApp-Flotas" alt="License"></a>
</p>

<p align="center">Driving routes from each fleet vehicle to a breakdown</p>

---

Prototype web map for fleet breakdowns: type the breakdown address and it draws the driving route from each fleet vehicle to it. It is a single Google Maps page (Places autocomplete plus Directions) with hardcoded vehicle and staff positions, inside an empty Shiny app.

## Quick start

Put a Google Maps API key in [`www/index.html`](www/index.html) line 7, from a Google Cloud project with billing on and the Maps JavaScript API, Places API and Directions API enabled, then open `www/index.html` in a browser and type a breakdown address; you compare the routes yourself. The Shiny files (`server.R`, `ui.R`) hold no logic: `server.R` is an empty server and `ui.R` is commented out.

## Herramientas y descuentos útiles

Si quieres servir la aplicación en tu propio servidor, esto encaja bien con ella:

- **[Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB)** — un VPS donde servir la aplicación; **hasta un 20 % de descuento** en tu primer plan de 12 meses o más (código `ZETQINFOOMAB`).
- **[Railway](https://railway.com?referralCode=QfZlHJ)** — para servir la aplicación sin mantener un servidor; **20 $ de crédito** al pasar a un plan de pago.
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — otro proyecto del mismo autor: un panel autoalojado que pone a trabajar el hardware que tienes parado en casa.
- Más herramientas y descuentos de los proyectos de GeiserX: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Algunos enlaces anteriores pueden ser enlaces de afiliado: si los usas, el autor puede recibir una pequeña comisión sin coste extra para ti, lo que ayuda a mantener este proyecto. Apoyo directo: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[GPL-3.0-or-later](LICENSE)
