# RdvMedecins - Een client-servervoorbeeld met NestJS en React

Deze repository hoort bij een cursus over het opnieuw opbouwen van een client-serverapplicatie voor het plannen van medische afspraken (`RdvMedecins`) met moderne hulpmiddelen. Ze bevat alleen dit README-bestand; de volledige cursus is online beschikbaar.

## 📖 Lees de cursus

**[https://stahe.github.io/nl-react-nestjs-sept-2026](https://stahe.github.io/nl-react-nestjs-sept-2026)**

## Over deze cursus

Dit document past een oorspronkelijke cursus uit 2014 (*Een client-servervoorbeeld - AngularJS 1.x / Spring 4*) aan aan actuele technologieën:
- De server, geschreven in Java met Spring MVC, wordt vervangen door een **NestJS**-server (TypeScript);
- de **AngularJS 1.x**-client wordt vervangen door een **React**-client (functiecomponenten, hooks);
- de kernfunctionaliteit en de database blijven in beginsel ongewijzigd, met als toevoeging authenticatie op basis van rollen (JWT), die in het origineel ontbrak.

Deze cursus is geschreven met behulp van de AI Claude (Anthropic), die het grootste deel van de code en de uitleg heeft gegenereerd; de auteur heeft de hele cursus getest en gevalideerd door het gegenereerde document te volgen.

## Inhoud van de cursus

1. **Inleiding** - Doelstellingen, vereisten, algemene architectuur van de applicatie
2. **Hoofdstuk 1** - De ontwikkelomgeving inrichten
3. **Hoofdstuk 2** - Inleiding tot NestJS
4. **Hoofdstuk 3** - De NestJS-server voor de applicatie RdvMedecins
5. **Hoofdstuk 4** - Inleiding tot React
6. **Hoofdstuk 5** - De React-client voor de applicatie RdvMedecins
7. **Hoofdstuk 6** - Conclusie en vervolgstappen

## Behandelde technologieën

- **Server**: NestJS, TypeORM, MySQL, JWT-authenticatie (`@nestjs/passport`, `@nestjs/jwt`), toegangscontrole op basis van rollen
- **Client**: React 19, Vite, TypeScript, hooks, i18next (internationalisering Frans/Engels), Bootstrap

## Vereisten

Voorkennis van NestJS of React is niet nodig. Basiskennis van JavaScript, HTTP en de opdrachtregel volstaat om de cursus met succes te doorlopen.

## Auteurs

De AI Claude (hoofdzakelijk) en Serge Tahé (code getest, cursus nagelezen door hem)
