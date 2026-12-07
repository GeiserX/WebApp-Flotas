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

## Apoya este proyecto

**Publicidad.** Los enlaces de alojamiento de abajo son enlaces de afiliado: si te registras con ellos, el autor recibe una comisión sin coste extra para ti.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): 20 % de descuento en tu primer plan.
- [Railway](https://railway.com?referralCode=QfZlHJ): 20 $ de crédito inicial.

Todas las ofertas de afiliado y las formas de apoyar a GeiserX están en [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).

[CashPilot](https://github.com/GeiserX/CashPilot) es un panel autoalojado que ejecuta aplicaciones de ingresos pasivos en el hardware que ya tienes. Lo que gana depende de tu país, tu proveedor de internet y tu hardware. Sus enlaces de registro son enlaces de referido que también apoyan estos proyectos.

Una estrella en GitHub ayuda a que otras personas encuentren el proyecto. También puedes apoyar el trabajo en [GitHub Sponsors](https://github.com/sponsors/geiserx), [Patreon](https://www.patreon.com/geiser) o [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)
