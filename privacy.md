---
layout: legal
title: Privacy policy
description: How ZebraMed handles personal data on zebramed.bio. No cookies, no cross-site tracking.
updated: 2026-12-08
---
{% assign c = site.data.company %}
{% if site.telemetry.enabled %}
In short: this website sets no cookies and does not follow you across other websites. It measures how its pages are read, for ZebraMed alone, with a random identifier kept in your browser for 13 months and without keeping your IP address, and you can turn this off. The only other personal data we receive through it is what you choose to send us by email.
{% else %}
In short: this website sets no cookies and does not track you. The only personal data we receive through it is what you choose to send us by email.
{% endif %}

## Who is responsible

The controller of the personal data described here is {{ c.name }}, {{ c.form.en }}, {{ c.address | join: ", " }}, RCS {{ c.rcs }} {{ c.siren }}. For any question about your data, or to exercise your rights, write to [{{ site.email }}](mailto:{{ site.email }}) or to the postal address above. ZebraMed has not appointed a data protection officer; this address is our point of contact.

## What the website collects

{% if site.telemetry.enabled %}
zebramed.bio is a static website: it sets no cookies, uses no advertising or social-media trackers and loads no third-party resources. Fonts, scripts, images and videos are all served from zebramed.bio. The only data it gathers by itself is the audience measurement described below, which runs on our own server and keeps a random identifier in your browser. That measurement meets the conditions under which the CNIL exempts audience measurement from consent, which is why the website has no cookie banner.
{% else %}
Nothing, by itself. zebramed.bio is a static website: it sets no cookies, uses no audience measurement, advertising or social-media trackers, stores nothing on your device and loads no third-party resources. Fonts, scripts, images and videos are all served from zebramed.bio. With no cookies or similar trackers, there is nothing to consent to, which is why the website has no cookie banner.
{% endif %}

Links to LinkedIn take you to LinkedIn's own website, which has its own privacy policy.

{% if site.telemetry.enabled %}
## Audience measurement

To see how the website is read and to improve it, we measure its audience ourselves, for ZebraMed's use only.

- **What we measure:** for each page view, the page; the date and time; the town or city, region and country, worked out from your IP address; the network your connection comes through, also worked out from your IP address: its number and the name of its operator, usually your internet provider, or your employer or university if it runs its own network; the kind of link that brought you (for example a search engine, LinkedIn or a label we put on our own links), never the address of the page you came from; your screen's width class; whether your device asks for reduced motion; the name of your browser and of your device's operating system (for example Firefox on Windows), without their versions; how long the page was open, visible, in focus and being read; how far you scrolled; the time spent on each section and animation; how far the platform animation played; and how often you used its controls and each kind of link (for example email or LinkedIn), including, for the links on the team and board cards, whose card it was. Each measurement carries two random numbers. The first stands for the page view and exists only while the page is open. The second stands for your browser: created on your first visit, it stays there for 13 months, after which a new one replaces it. Later visits do not extend it. This second number lets us count visitors rather than page views, see whether they come back and which kind of link first brought them, on this website only.
- **What we do not collect:** cookies, any identifier other than the random number above, your IP address (used in passing to find the town or city and the network and to block abuse, then discarded, never stored or logged), the address of the page you came from, anything you type and mouse movements.
- **Purpose:** audience statistics, to understand how the website is read and to improve it, for ZebraMed alone. The data is not combined with other data, and is used neither to follow you on other websites nor to identify you. Network names serve only to understand our audience as a whole, never to contact an organisation or a person.
- **Legal basis:** our legitimate interest in understanding how our website is used (Article 6(1)(f) GDPR). The measurement follows the conditions the CNIL sets for audience measurement exempt from consent.
- **Who receives it:** the members of the ZebraMed team concerned, through an internal dashboard. The data is stored on servers we operate at Hetzner Online GmbH in Germany, which acts as our processor. Encrypted backups of our database are kept by Wasabi in the European Union, which cannot read them. We do not sell or pass on this data.
- **How long we keep it:** 13 months at most, after which it is deleted. Backup copies are overwritten within a further month.
- **Your rights:** the box below shows this browser's identifier. If you send it to us, we will show you the measurements recorded under it or erase them (Articles 11(2), 15 and 17 GDPR). Without it, we cannot tell which measurements are yours. The button below stops any further measurement.
- **How to turn it off:** use the button below. It deletes this browser's identifier and stops any further measurement. Your choice applies to this browser only, and it is then the only thing the website stores on your device. If you clear your browser's data, or your browser clears it after some weeks without a visit (Safari does), you will need to choose again. If your browser sends a Global Privacy Control or Do Not Track signal, nothing is measured and no identifier is kept.

<div class="measure-choice" data-telemetry-optout data-off-label="Turn off measurement" data-on-label="Turn measurement back on" data-status-on="Measurement is on in this browser." data-status-off="Measurement is off in this browser." data-status-signal="Your browser sends a Global Privacy Control or Do Not Track signal, so nothing is measured." hidden><p><button type="button" class="btn btn-outline btn-sm">Turn off measurement</button> <span role="status"></span></p><p data-telemetry-id hidden>This browser's identifier: <code></code></p></div>
{% endif %}

## Our host's server logs

Like any web server, the one that delivers this website receives your IP address and the technical details of each request (the page requested, its date and time, your browser). Our host, {{ c.host.name }} ({{ c.host.service }}), logs visitors' IP addresses for security purposes. It does so as a controller in its own right, under the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement); ZebraMed does not receive or use these logs. GitHub may process them in the United States. It is certified under the EU–U.S. Data Privacy Framework, which the European Commission recognised as providing adequate protection on 10 July 2023, and also relies on the Commission's standard contractual clauses.

## When you email us

When you write to us, for example with the "Start a validation pilot" or "Contact investor relations" buttons (which open your own email software), we process the data you choose to send: your name, email address, organisation and role, the content of your message and any attachments.

- **Purpose:** to answer you and, where relevant, to discuss and follow up a pilot, partnership, investment or other business relationship.
- **Legal basis:** our legitimate interest in answering the people who contact us and in developing our business relationships (Article 6(1)(f) GDPR), or steps taken at your request before entering into a contract (Article 6(1)(b) GDPR).
- **Is it required?** No. Writing to us is voluntary; without your contact details we simply cannot reply.
- **Who receives it:** the members of the ZebraMed team concerned, and our email service providers, which act as processors on our behalf: Hetzner Online GmbH (Germany), which hosts our mail server, and Microsoft (Microsoft 365). Where Microsoft processes data outside the European Union, the transfer is covered by the EU–U.S. Data Privacy Framework and the Commission's standard contractual clauses. We do not sell your data or pass it on for marketing.
- **How long we keep it:** up to three years after our last exchange if no contract follows. If a contract follows, for its duration and then for the legal limitation period of five years; documents we must keep for accounting purposes are kept for ten years.

We do not use your data for automated decision-making or profiling.

## Your rights

Under the General Data Protection Regulation (GDPR) and the French Data Protection Act (loi Informatique et Libertés), you can ask to access, rectify or erase your data, restrict its processing, object to it and, where applicable, receive it in a portable format. You can also give instructions on what should happen to your data after your death. Write to [{{ site.email }}](mailto:{{ site.email }}); we answer within one month.

If you believe your rights have not been respected, you can lodge a complaint with the CNIL, 3 place de Fontenoy, TSA 80715, 75334 Paris Cedex 07, France ([cnil.fr](https://www.cnil.fr)), or with the data protection authority of the EU country where you live or work.

## Security

The website is served only over an encrypted connection (HTTPS). Access to the emails you send us is limited to the people who need them, and our providers apply security measures appropriate to the risks.

## Changes to this policy

We will update this policy if the way we handle personal data changes, for example if the website starts collecting new data. The date at the top of the page shows the current version.

<section id="fr" class="legal-fr" lang="fr" markdown="1">

## Politique de confidentialité

*Version française. Dernière mise à jour : {% include date-fr.html date=page.updated %}.*

{% if site.telemetry.enabled %}
En bref : ce site ne dépose aucun cookie et ne vous suit pas sur d'autres sites. Il mesure la façon dont ses pages sont lues, pour le seul usage de ZebraMed, au moyen d'un identifiant aléatoire conservé 13 mois dans votre navigateur et sans conserver votre adresse IP, et vous pouvez désactiver cette mesure. Les seules autres données personnelles que nous recevons par son intermédiaire sont celles que vous choisissez de nous envoyer par courriel.
{% else %}
En bref : ce site ne dépose aucun cookie et ne vous suit pas. Les seules données personnelles que nous recevons par son intermédiaire sont celles que vous choisissez de nous envoyer par courriel.
{% endif %}

### Responsable du traitement

Le responsable des traitements décrits ici est {{ c.name }}, {{ c.form.fr }}, {{ c.address | join: ", " }}, RCS {{ c.rcs }} {{ c.siren }}. Pour toute question sur vos données ou pour exercer vos droits, écrivez à [{{ site.email }}](mailto:{{ site.email }}) ou à l'adresse postale ci-dessus. ZebraMed n'a pas désigné de délégué à la protection des données ; cette adresse est notre point de contact.

### Ce que le site collecte

{% if site.telemetry.enabled %}
zebramed.bio est un site statique : il ne dépose aucun cookie, n'utilise aucun traceur publicitaire ou de réseau social et ne charge aucune ressource tierce. Les polices, scripts, images et vidéos sont tous servis depuis zebramed.bio. Les seules données qu'il recueille par lui-même sont celles de la mesure d'audience décrite ci-dessous, qui fonctionne sur notre propre serveur et conserve un identifiant aléatoire dans votre navigateur. Cette mesure respecte les conditions dans lesquelles la CNIL dispense la mesure d'audience de consentement ; c'est pourquoi le site n'affiche pas de bandeau cookies.
{% else %}
Rien, par lui-même. zebramed.bio est un site statique : il ne dépose aucun cookie, n'utilise aucun outil de mesure d'audience, de publicité ou de réseau social, n'enregistre rien sur votre appareil et ne charge aucune ressource tierce. Les polices, scripts, images et vidéos sont tous servis depuis zebramed.bio. En l'absence de cookie ou de traceur, aucun consentement n'est à recueillir ; c'est pourquoi le site n'affiche pas de bandeau cookies.
{% endif %}

Les liens vers LinkedIn vous conduisent sur le site de LinkedIn, qui dispose de sa propre politique de confidentialité.

{% if site.telemetry.enabled %}
### Mesure d'audience

Pour comprendre comment le site est lu et l'améliorer, nous mesurons nous-mêmes son audience, pour le seul usage de ZebraMed.

- **Ce que nous mesurons :** pour chaque page vue, la page ; la date et l'heure ; la ville, la région et le pays, déduits de votre adresse IP ; le réseau par lequel passe votre connexion, également déduit de votre adresse IP : son numéro et le nom de son opérateur, en général votre fournisseur d'accès à internet, ou votre employeur ou votre université s'il exploite son propre réseau ; le type de lien qui vous a amené (par exemple un moteur de recherche, LinkedIn ou une étiquette que nous plaçons sur nos propres liens), jamais l'adresse de la page d'où vous venez ; la catégorie de largeur de votre écran ; si votre appareil demande des animations réduites ; le nom de votre navigateur et du système d'exploitation de votre appareil (par exemple Firefox sous Windows), sans leur version ; la durée pendant laquelle la page était ouverte, visible, active et lue ; jusqu'où vous l'avez fait défiler ; le temps passé sur chaque section et chaque animation ; jusqu'où l'animation de la plateforme a été lue ; et le nombre d'utilisations de ses commandes et de chaque type de lien (par exemple courriel ou LinkedIn), y compris, pour les liens des fiches de l'équipe et des conseils, la personne concernée. Chaque mesure porte deux numéros aléatoires. Le premier représente la page vue et n'existe que tant que la page est ouverte. Le second représente votre navigateur : créé lors de votre première visite, il y est conservé 13 mois, après quoi un nouveau le remplace. Vos visites suivantes ne prolongent pas cette durée. Ce second numéro nous permet de compter les visiteurs plutôt que les pages vues, de savoir s'ils reviennent et quel type de lien les a amenés la première fois, sur ce site uniquement.
- **Ce que nous ne collectons pas :** les cookies, tout identifiant autre que le numéro aléatoire ci-dessus, votre adresse IP (utilisée au passage pour déterminer la ville et le réseau et bloquer les abus, puis écartée, jamais conservée ni journalisée), l'adresse de la page d'où vous venez, ce que vous saisissez et les mouvements de la souris.
- **Finalité :** des statistiques d'audience, pour comprendre comment le site est lu et l'améliorer, pour le seul usage de ZebraMed. Ces données ne sont pas croisées avec d'autres et ne servent ni à vous suivre sur d'autres sites ni à vous identifier. Le nom des réseaux ne sert qu'à comprendre notre audience dans son ensemble, jamais à contacter une organisation ou une personne.
- **Base légale :** notre intérêt légitime à comprendre l'utilisation de notre site (article 6.1.f du RGPD). La mesure respecte les conditions fixées par la CNIL pour la mesure d'audience exemptée de consentement.
- **Destinataires :** les membres de l'équipe ZebraMed concernés, au moyen d'un tableau de bord interne. Les données sont hébergées sur des serveurs que nous exploitons chez Hetzner Online GmbH en Allemagne, qui agit en qualité de sous-traitant. Les sauvegardes chiffrées de notre base de données sont conservées par Wasabi dans l'Union européenne, qui ne peut pas les lire. Nous ne vendons ni ne transmettons ces données.
- **Durée de conservation :** 13 mois au plus, après quoi elles sont supprimées. Les copies de sauvegarde sont remplacées dans le mois qui suit.
- **Vos droits :** le cadre ci-dessous indique l'identifiant de ce navigateur. Si vous nous le communiquez, nous vous communiquerons les mesures enregistrées sous cet identifiant ou les effacerons (articles 11.2, 15 et 17 du RGPD). Sans lui, nous ne pouvons pas savoir quelles mesures vous concernent. Le bouton ci-dessous met fin à toute nouvelle mesure.
- **Désactiver la mesure :** utilisez le bouton ci-dessous. Il efface l'identifiant de ce navigateur et met fin à toute nouvelle mesure. Votre choix ne vaut que pour ce navigateur, et c'est alors la seule information que le site enregistre sur votre appareil. Si vous effacez les données de votre navigateur, ou si celui-ci les efface après quelques semaines sans visite (c'est le cas de Safari), il faudra choisir de nouveau. Si votre navigateur envoie un signal Global Privacy Control ou Do Not Track, rien n'est mesuré et aucun identifiant n'est conservé.

<div class="measure-choice" data-telemetry-optout data-off-label="Désactiver la mesure" data-on-label="Réactiver la mesure" data-status-on="La mesure est active dans ce navigateur." data-status-off="La mesure est désactivée dans ce navigateur." data-status-signal="Votre navigateur envoie un signal Global Privacy Control ou Do Not Track : rien n'est mesuré." hidden><p><button type="button" class="btn btn-outline btn-sm">Désactiver la mesure</button> <span role="status"></span></p><p data-telemetry-id hidden>Identifiant de ce navigateur : <code></code></p></div>
{% endif %}

### Journaux de connexion de notre hébergeur

Comme tout serveur web, celui qui diffuse ce site reçoit votre adresse IP et les informations techniques de chaque requête (page demandée, date et heure, navigateur). Notre hébergeur, {{ c.host.name }} ({{ c.host.service }}), enregistre l'adresse IP des visiteurs à des fins de sécurité. Il le fait en qualité de responsable de traitement distinct, conformément à la [déclaration de confidentialité de GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) ; ZebraMed ne reçoit ni n'utilise ces journaux. GitHub peut les traiter aux États-Unis. Il est certifié au titre du cadre de protection des données UE–États-Unis (Data Privacy Framework), reconnu comme offrant un niveau de protection adéquat par la Commission européenne le 10 juillet 2023, et recourt également aux clauses contractuelles types de la Commission.

### Lorsque vous nous écrivez

Lorsque vous nous écrivez, par exemple au moyen des boutons « Start a validation pilot » ou « Contact investor relations » (qui ouvrent votre propre logiciel de messagerie), nous traitons les données que vous choisissez de nous transmettre : vos nom, adresse électronique, organisation et fonction, le contenu de votre message et ses éventuelles pièces jointes.

- **Finalité :** vous répondre et, le cas échéant, discuter et assurer le suivi d'un pilote, d'un partenariat, d'un investissement ou de toute autre relation d'affaires.
- **Base légale :** notre intérêt légitime à répondre aux personnes qui nous contactent et à développer nos relations d'affaires (article 6.1.f du RGPD), ou des mesures précontractuelles prises à votre demande (article 6.1.b du RGPD).
- **Caractère obligatoire :** aucun. Nous écrire est facultatif ; sans vos coordonnées, nous ne pouvons simplement pas vous répondre.
- **Destinataires :** les membres de l'équipe ZebraMed concernés et nos prestataires de messagerie, qui agissent en qualité de sous-traitants pour notre compte : Hetzner Online GmbH (Allemagne), qui héberge notre serveur de messagerie, et Microsoft (Microsoft 365). Lorsque Microsoft traite des données hors de l'Union européenne, le transfert est encadré par le Data Privacy Framework UE–États-Unis et les clauses contractuelles types de la Commission. Nous ne vendons pas vos données et ne les transmettons pas à des fins de prospection.
- **Durée de conservation :** trois ans au plus après notre dernier échange si aucun contrat n'est conclu. Si un contrat est conclu, pendant sa durée puis pendant le délai de prescription légal de cinq ans ; les pièces que nous devons conserver à des fins comptables sont conservées dix ans.

Vos données ne font l'objet d'aucune décision automatisée ni d'aucun profilage.

### Vos droits

Conformément au règlement général sur la protection des données (RGPD) et à la loi Informatique et Libertés, vous pouvez demander l'accès à vos données, leur rectification ou leur effacement, la limitation de leur traitement, vous y opposer et, le cas échéant, en obtenir la portabilité. Vous pouvez également définir des directives relatives au sort de vos données après votre décès. Écrivez à [{{ site.email }}](mailto:{{ site.email }}) ; nous répondons dans un délai d'un mois.

Si vous estimez que vos droits ne sont pas respectés, vous pouvez introduire une réclamation auprès de la CNIL, 3 place de Fontenoy, TSA 80715, 75334 Paris Cedex 07 ([cnil.fr](https://www.cnil.fr)), ou de l'autorité de protection des données du pays de l'Union européenne où vous résidez ou travaillez.

### Sécurité

Le site n'est servi que par une connexion chiffrée (HTTPS). L'accès aux courriels que vous nous adressez est limité aux personnes qui en ont besoin, et nos prestataires appliquent des mesures de sécurité adaptées aux risques.

### Modifications

Nous mettrons cette politique à jour si notre traitement des données personnelles évolue, par exemple si le site venait à collecter de nouvelles données. La date indiquée en haut de la page correspond à la version en vigueur.

</section>
