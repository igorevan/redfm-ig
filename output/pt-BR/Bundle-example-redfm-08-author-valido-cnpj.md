# Bundle 8 de exemplo do REDFM (Author válido - CNPJ) - Guia de Implementação do Registro Eletrônico de Dispensação ou Fornecimento de Medicamento (REDFM) da RNDS v1.0.0

## Exemplo Bundle: Bundle 8 de exemplo do REDFM (Author válido - CNPJ)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "example-redfm-08-author-valido-cnpj",
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-12334",
    "value" : "60eabcf4-27fe-4409-9e22-890d3d23ce7d"
  },
  "type" : "document",
  "timestamp" : "2026-06-20T14:59:51.244-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:58e54a1d-550e-48bc-9e09-6230c972078a",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "58e54a1d-550e-48bc-9e09-6230c972078a",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSRegistroEletronicoDispensacaoFornecimentoMedicamentos"]
      },
      "status" : "final",
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento",
          "code" : "REDFM"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "33839066808"
        }
      },
      "date" : "2026-06-20",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "83588144000132"
        }
      }],
      "title" : "Registro Eletrônico de Dispensação ou Fornecimento de Medicamentos",
      "section" : [{
        "title" : "Medicamentos Dispensados",
        "code" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "56445-0"
          }]
        },
        "entry" : [{
          "reference" : "urn:uuid:a54219b8-f741-4c47-b662-e4f8dfa49ab6"
        },
        {
          "reference" : "urn:uuid:1a9af1c7-1010-4b4d-9391-abf319c4fea9"
        },
        {
          "reference" : "urn:uuid:8352374b-dd32-4091-b381-35c9b31a8e2d"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:a54219b8-f741-4c47-b662-e4f8dfa49ab6",
    "resource" : {
      "resourceType" : "MedicationDispense",
      "id" : "a54219b8-f741-4c47-b662-e4f8dfa49ab6",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSDispensacaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/dispensed-item-id",
        "value" : "e6f89964-b218-4fb3-9603-e0897c5c2181"
      }],
      "status" : "completed",
      "category" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      },
      "medicationReference" : {
        "reference" : "urn:uuid:c509592e-d4ec-45fd-8603-60daf58ae739"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "33839066808"
        }
      },
      "performer" : [{
        "id" : "pharmacist",
        "actor" : {
          "reference" : "urn:uuid:f08edf47-df0b-41a9-8786-95dca79bb399"
        }
      }],
      "authorizingPrescription" : [{
        "id" : "in-rnds",
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
          "value" : "ec918ffe-23e1-42bc-8eb4-5f32fc6200d7"
        }
      }],
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDispensacaoRealizada",
          "code" : "fully-dispensing"
        }]
      },
      "quantity" : {
        "value" : 10,
        "unit" : "Comprimido",
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
        "code" : "19"
      },
      "whenHandedOver" : "2026-06-20T14:59:51.244-03:00",
      "receiver" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "700004841233002"
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:c509592e-d4ec-45fd-8603-60daf58ae739",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "c509592e-d4ec-45fd-8603-60daf58ae739",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil24441574805"
        }]
      },
      "manufacturer" : {
        "identifier" : {
          "system" : "https://saude.gov.br/sid/cnpj",
          "value" : "83588144000138"
        }
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      },
      "batch" : {
        "lotNumber" : "587AT765H",
        "expirationDate" : "2027-10-31"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:1a9af1c7-1010-4b4d-9391-abf319c4fea9",
    "resource" : {
      "resourceType" : "MedicationDispense",
      "id" : "1a9af1c7-1010-4b4d-9391-abf319c4fea9",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSDispensacaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/dispensed-item-id",
        "value" : "e6f89964-b218-4fb3-9603-e0897c5c2181"
      }],
      "status" : "completed",
      "category" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      },
      "medicationReference" : {
        "reference" : "urn:uuid:05b1af54-94cd-4766-ad8f-d39bdb23eafe"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "33839066808"
        }
      },
      "performer" : [{
        "actor" : {
          "reference" : "urn:uuid:f08edf47-df0b-41a9-8786-95dca79bb399"
        }
      }],
      "authorizingPrescription" : [{
        "id" : "in-rnds",
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
          "value" : "5923026f-c64b-42b7-81b8-c282c7822828"
        }
      }],
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDispensacaoRealizada",
          "code" : "fully-dispensing"
        }]
      },
      "quantity" : {
        "value" : 10,
        "unit" : "Comprimido",
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
        "code" : "19"
      },
      "whenHandedOver" : "2026-06-20T14:59:51.244-03:00",
      "receiver" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "700004841233002"
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:05b1af54-94cd-4766-ad8f-d39bdb23eafe",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "05b1af54-94cd-4766-ad8f-d39bdb23eafe",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil27983500460"
        }]
      },
      "manufacturer" : {
        "identifier" : {
          "system" : "https://saude.gov.br/sid/cnpj",
          "value" : "83588144000138"
        }
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      },
      "batch" : {
        "lotNumber" : "587AT76587687H",
        "expirationDate" : "2026-11-20"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:8352374b-dd32-4091-b381-35c9b31a8e2d",
    "resource" : {
      "resourceType" : "MedicationDispense",
      "id" : "8352374b-dd32-4091-b381-35c9b31a8e2d",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSDispensacaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/dispensed-item-id",
        "value" : "e6f89964-b218-4fb3-9603-e0897c5c2181"
      }],
      "status" : "completed",
      "category" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      },
      "medicationReference" : {
        "reference" : "urn:uuid:053ecfcf-ba49-43e1-a0a3-442dfab3b6c1"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "33839066808"
        }
      },
      "performer" : [{
        "actor" : {
          "reference" : "urn:uuid:f08edf47-df0b-41a9-8786-95dca79bb399"
        }
      }],
      "authorizingPrescription" : [{
        "id" : "in-rnds",
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
          "value" : "5923026f-c64b-42b7-81b8-c282c63546"
        }
      }],
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDispensacaoRealizada",
          "code" : "fully-dispensing"
        }]
      },
      "quantity" : {
        "value" : 1.0,
        "unit" : "Comprimido",
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
        "code" : "19"
      },
      "whenHandedOver" : "2026-06-20T14:59:51.244-03:00",
      "receiver" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "700004841233002"
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:053ecfcf-ba49-43e1-a0a3-442dfab3b6c1",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "053ecfcf-ba49-43e1-a0a3-442dfab3b6c1",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil20832536006"
        }]
      },
      "manufacturer" : {
        "identifier" : {
          "system" : "https://saude.gov.br/sid/cnpj",
          "value" : "83588144000138"
        }
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      },
      "batch" : {
        "lotNumber" : "587AT7HJKJH6255765H",
        "expirationDate" : "2026-09-27"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:f08edf47-df0b-41a9-8786-95dca79bb399",
    "resource" : {
      "resourceType" : "PractitionerRole",
      "id" : "f08edf47-df0b-41a9-8786-95dca79bb399",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSLotacaoProfissional"]
      },
      "active" : true,
      "practitioner" : {
        "reference" : "urn:uuid:a21d5e5b-9443-4b5f-8b6e-866317682293"
      },
      "organization" : {
        "reference" : "urn:uuid:1756fd72-7d86-496c-a2bd-8ecbb75daa75"
      },
      "code" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
          "code" : "223405"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:a21d5e5b-9443-4b5f-8b6e-866317682293",
    "resource" : {
      "resourceType" : "Practitioner",
      "id" : "a21d5e5b-9443-4b5f-8b6e-866317682293",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSProfissional"]
      },
      "identifier" : [{
        "type" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code" : "TAX"
          }]
        },
        "system" : "https://saude.gov.br/sid/cpf",
        "value" : "31687007039"
      },
      {
        "use" : "official",
        "type" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code" : "RPH"
          }]
        },
        "system" : "https://saude.gov.br/sid/crf-sp",
        "value" : "154735"
      }],
      "active" : true
    }
  },
  {
    "fullUrl" : "urn:uuid:1756fd72-7d86-496c-a2bd-8ecbb75daa75",
    "resource" : {
      "resourceType" : "Organization",
      "id" : "1756fd72-7d86-496c-a2bd-8ecbb75daa75",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSEstabelecimentoSaude"]
      },
      "identifier" : [{
        "system" : "https://saude.gov.br/sid/cnes",
        "value" : "5354072"
      }],
      "active" : true
    }
  }]
}

```
