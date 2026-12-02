---
title: Hikube API v1.7.2
authors: [hikube]
tags: [release]
---

Questa versione correttiva elenca le istanze collegate a una sottorete, con il loro indirizzo. I piani di backup restano al loro posto durante le operazioni di manutenzione della piattaforma, e la descrizione del campo `status` indica l'elenco chiuso dei suoi valori.

<!-- truncate -->

## Aggiunto

- **Rete** — `GET /network/v1alpha1/projects/{projectId}/vpcs/{vpcName}/subnets/{subnetName}/members` elenca i membri di una sottorete: per ogni istanza collegata, il suo identificativo, il suo nome e il suo indirizzo IPv4 su questa sottorete. L'indirizzo resta vuoto finché l'istanza è arrestata o in avvio. L'elenco è paginato (100 elementi per impostazione predefinita, al massimo 500) e ordinato per nome.

## Modificato

Queste modifiche cambiano un comportamento esistente dell'API.

- **Stato delle risorse** — Il campo `status` di bucket, dischi, istanze, cluster Kubernetes, database gestiti, VPC e progetti dichiara ora l'elenco chiuso dei suoi valori nella descrizione OpenAPI. I valori non cambiano. Un nuovo valore sarà annunciato nel changelog prima di essere restituito.

## Corretto

- **Backup** — Un piano di backup poteva scomparire durante un'operazione di manutenzione della piattaforma. I piani ora restano al loro posto.

- **Istanze VM** — Un'istanza la cui macchina virtuale non è ancora leggibile restituisce lo stato `unknown` invece di una stringa vuota.

- **Autorizzazione** — Un identificativo di progetto o di organizzazione malformato viene rifiutato con un errore 403 invece di un errore 500. Senza diritti su un'organizzazione sospesa, la risposta è ora lo stesso errore 403 di un'organizzazione sconosciuta.
