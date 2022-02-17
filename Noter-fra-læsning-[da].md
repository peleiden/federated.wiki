# Sørens noter fra at læse artikler
## What is FL
- PySyft-guiden siger meget lidt, men viser MNIST-eksempel med virtuelle arbejdere, der gør det ud for klienter
## Den oprindelige Google-artikel, der introducerer begrebet
- Motiverer problemet med fokus på privatliv og interessant data on the edge
- Introducerer FL-metode baseret på iterative model-middelværdier, hvilket de tester empirisk.
- Metode robust overfor variabilitet i data (ubalanceret og ikke-IID) 
- Hovedproblem: Omkostning ved kommunikation
- Idé: Lokale datasæt, lokale opdateringer, global model
- Introducerer den simple FedAvg-algoritme
- Understeger billedklassifikation og sprogmodeller som oplagte anvendelser
- Optim.-problemet er kendetegnet ved:
    - Lokale datasæt er ikke repræsentative for populationsfordeling (gør dem ikke-IID).
    - Lokale datasæt ubalancerede.
    - Mange klienter (massiv distribution)
    - Begrænset kommunikation.
- Arbejder i kommunikationsrunder, hvor en tilfældig delmængde af klienter er valgt og den globale tilstand sendes ud til dem. Disse klienter returnerer lokale opdateringer og serveren aggregerer disse.
- For at få mere compute pr kommunikation, der er to idéer
    - Flere klienter
    - Mere lokal arbejde (flere lokale epoker) pr. runde'
- De kører en baseline FedSGD. Her vælges en andel klienter og hver klient beregner gradient på lokal data, som returneres og midles til global opdatering.
- De ændrer så baselinen ved at lave hver klient kører flere batches og så er det FedAvg.
- Hyperparametre i FedAvg: 
    - C: Andelen af klienter, der arbejder hver global iteration. De kører bl. a. 0.5 og 1
    - E: Antallet af lokale epoker. De kører bl. a. 1, 5, 20
    - B: Lokal batch-size. De kører bl. a. uendelig (hele lokal datasæt), 10 og 50
- De kører nogle simple modeller på MNIST og et par andre cases.
- De laver to partitioneringer på MNIST: IID og en bestemt opdeling, hvor de sorterer data og fordeler dataen grupperet til klienter.
- De tester på højere værdier af C og finder, at højere C er vigtigere for ikke-IID. De ender med at vælge C=0.1
- De tester højere B og E og viser, at flere lokale opdateringer (lavere B og højere E) giver rigtig god respons. De siger, at første prioritet skal være lav B. (så der er ingen grund til at køre med flere FP per batch).
- For meget store værdier af E, der er divergens (giga overfit på lokale datasæt). De anbefaler decay på E i løbet af træning af store modeller.
- De havde 100 klienter for MNIST

## Artiklen om det der Ensemble Distillation
- Fokus: Situationer, hvor modeller ikke er helt ens på alle klienter og på serveren.
- I stedet for at aggregere med middelværdi, aggregerer de med ensemble distillation
- Har i introduktionen og related work en masse gode links til versioner af FedAvg
- De kalder deres algoritme for FedDF
- Idéen er at betragte alle de lokalt opdaterede modeller som et ensemble, som tilsammen er "lærer" for server-modellen, der er "elev".
- Der køres en iterativ destilleringsprocedure ("modelfusion"), hvor "student" trænes af ensemblet vha. unlabeled data.
- De tester på en række cases baseret på både noget CIFAR10 og noget NLP, men ingen MNIST.
- Bruger Dirichilet-fordeling til at lave ubalanceret data. Virker som en god idé.
- De laver kvalitativ analyse af metode og diskutere nogle typiske cases.

## Bogen om FL
- Har en fed oversigt over kendetegn ved FL, både cross-silo og cross-device i introduktionen
- Har god opdeling af de typiske skridt i algoritmen (klientudvælgelse, udsendelse, klientberegning, aggregering af lokale resultater, modelopdatering).
- Virker også, som om der en del fokus på praktiske problemer ved anvendelse til læsere som Sergey Brin og Tim Cook
- Der er afsnit om at fjerne serveren og gøre det fuldt peer2peer. Der er en masse nørdede algoritmiske udfordringer her.
- Nævner, at cross-silo kunne have opdeling ved features: Det er s'gu interessant, mine svende!
### Metoder til forskellige problemer
- Ikke-IID
    - 