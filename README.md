<h1><picture>
  <source media="(max-width: 520px)" srcset="assets/masthead-mobile.png">
  <img src="assets/masthead.png" width="100%" alt="Christopher Valle — Software Engineer, with Ricky the ASCII cat">
</picture></h1>

<h2><span><img src="assets/mark-transit.svg" width="32" height="32" alt="">&nbsp;<span>NYC Mobility Observatory</span></span></h2>

Pick a neighborhood on my map to compare yellow-cab drop-offs with estimated subway entries at a nearby station, hour by hour. For three Decembers running, subway entries dropped more sharply after Christmas at Union Square than at Rockefeller Center.

<picture>
  <source media="(max-width: 520px)" srcset="assets/subway-mobile.png">
  <img src="assets/subway-desktop.png" width="100%" alt="Change in estimated subway entries, December 26–30, against matching weekdays from December 1–21. Rockefeller Center fell 12.4% in 2023, 13.6% in 2024, and 11.7% in 2025. Union Square fell 37.5%, 32.6%, and 38.5% in those same years.">
</picture>

I archive each month’s inputs so I can rerun the [Python and DuckDB pipeline](https://github.com/christophervalle85/nyc-mobility-observatory) even after the city updates its data. The September 2026 pilot included **3.88 million taxi records**. Two offline reruns reproduced all nine output files byte for byte.

## More projects

<table role="presentation">
  <tbody>
    <tr>
      <td width="76" valign="top"><img src="assets/mark-training.svg" width="52" height="52" alt=""></td>
      <td valign="top"><strong><a href="https://github.com/christophervalle85/fitness-app">Training Ledger</a></strong><br>
        An offline iPhone workout planner built with SwiftUI and SwiftData. It restores unfinished sessions and counts a repeated lock-screen tap as a single logged set.</td>
    </tr>
    <tr>
      <td width="76" valign="top"><img src="assets/mark-container.svg" width="52" height="52" alt=""></td>
      <td valign="top"><strong><a href="https://github.com/christophervalle85/ContainerGuard">ContainerGuard</a></strong><br>
        A FastAPI service queues container scans while a separate worker runs Trivy. PostgreSQL keeps the findings and policy decisions available when the application containers are recreated.</td>
    </tr>
    <tr>
      <td width="76" valign="top"><img src="assets/mark-evidence.svg" width="52" height="52" alt=""></td>
      <td valign="top"><strong><a href="https://github.com/christophervalle85/IRSnapshot">IRSnapshot</a></strong><br>
        A Python command-line tool for Windows investigations. Its standalone HTML reports link findings to the records that triggered them and show which evidence sources were unavailable.</td>
    </tr>
  </tbody>
</table>

<p align="left">
  <a href="https://christopher-valle-portfolio.vercel.app/"><img src="assets/footer-portfolio.svg" width="88" height="34" alt="Portfolio"></a>
  <a href="https://christopher-valle-portfolio.vercel.app/assets/christopher_valle_resume.pdf" title="Résumé (PDF)"><img src="assets/footer-resume.svg" width="84" height="34" alt="Résumé (PDF)"></a>
  <a href="https://www.linkedin.com/in/christophervalle8/"><img src="assets/footer-linkedin.svg" width="92" height="34" alt="LinkedIn"></a>
</p>
