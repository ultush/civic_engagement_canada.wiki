This page keeps track of rows of data changed, transformed or deleted, to enable replication of same steps from source data. If its an obvious error, an update request was submitted to the data owner (where input was an option), to eliminate the time it would take others repeating he data cleanup process.

Reference is by BN ( Business number) as it is the unique identifier used by Industry Canada

# Charities Identification data file
## Data changed

Basic Algorithm: Group records by City, obvious errors are usually single records

BN 801277492RR0001 Changed FIELD City from "2211 WESBROOK MALL VANCOUVER" to "VANCOUVER"

BN 801277492RR0001 Changed FIELD Address Line 2 from "KOERNER PAVILLON, UBC HOSPITAL" to "KOERNER PAVILLON, UBC HOSPITAL, 2211 WESBROOK MALL"

BN 108084658RR0113 Changed FIELD City from "36 MILL STREET" to "KILLALOE"

BN 108084658RR0113 Changed FIELD Address Line 2 from "" to "36 MILL STREET"

Basic Algorithm: Group records by city, Check for one character difference between city names, IF same postal code, correct error to official name (found by Google search)

BN 132077330RR0001 Changed FIELD City from "ALISA CRAIG" to "AILSA CRAIG" 

BN 119291706RR0001 Changed FIELD City from "AMELIASBURG" to "AMELIASBURGH" official name

BN 891917577RR0001 Changed FIELD City from "AMELIASBURG" to "AMELIASBURGH" official name

BN 863584017RR0001 Changed FIELD City from "AMHURSTBURG" to "AMHERSTBURG"

BN 849966460RR0001 Changed FIELD City from "AWERES TWP" to "AAWERES TWP."

BN 119269702RR0002 Changed FIELD City from "AYLMER,ONTARIO" to "AYLMER"

BN 890801178RR0001 Changed FIELD City from "BARRY BAY" to "BARRY'S BAY"

BN 107653347RR0001 Changed FIELD City from "BARRYS'S BAY" to "BARRY'S BAY"

BN 887586790RR0002 Changed FIELD City from "BAYFEILD" to "BAYFIELD"

BN 107876476RR0005 Changed FIELD City from "BLEZARD VALEY" to "BAYFIELD"

BN 849010079RR0001 Changed FIELD City from "BRAMTPTON" to "BRAMPTON"

BN 891304495RR0001 Changed FIELD City from "BRANFORD" to "BRANTFORD"
