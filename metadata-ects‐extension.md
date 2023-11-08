extensions:InstitutionIdentifierExtension
An identifier that identifies the institution.

In the Netherlands this is called: BRIN code.
"De Basisregistratie Instellingen (BRIN) is een register dat door het Nederlandse Ministerie van OCW / DUO wordt uitgegeven en alle scholen en aanverwante instellingen bevat."

Thans alleen beschikbaar als downloadable zip:
https://www.duo.nl/open_onderwijsdata/images/basisgegevens-instellingen.zip
Zie eerste kolom: NR_ADMINISTRATIE
Het nummer van de organisatie in BRIN.

Voorbeelden:
-00BX (BRIN-nummer instelling)
-26ED00 (BRIN-nummer vestiging)
-10305 (nummer Bevoegd Gezag)
-641 (nummer Administratie Kantoor)

Example:
Instellingscode Hogeschool Rotterdam (Brin): 22OJ


{
   "extensions:InstitutionIdentifierExtension": {
      "@context":"https://w3id.org/openbadges/extensions/InstitutionIdentifierExtension/context.json",
      "type": ["Extension", "extensions:InstitutionIdentifierExtension"],
      "InstitutionIdentifier": "22OJ"
   }
}

