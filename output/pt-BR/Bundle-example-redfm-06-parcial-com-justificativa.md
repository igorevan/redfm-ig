# Bundle 6 de exemplo do REDFM (Parcial com Justificativa) - Guia de Implementação do Registro Eletrônico de Dispensação ou Fornecimento de Medicamento (REDFM) da RNDS v1.0.0

## Exemplo Bundle: Bundle 6 de exemplo do REDFM (Parcial com Justificativa)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "example-redfm-06-parcial-com-justificativa",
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
          "value" : "700004841233002"
        }
      },
      "date" : "2026-06-20",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "5354072"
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
      },
      {
        "title" : "Informações da Prescrição",
        "code" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "57828-6"
          }]
        },
        "section" : [{
          "title" : "Motivo(s) da Prescrição",
          "code" : {
            "coding" : [{
              "system" : "http://loinc.org",
              "code" : "75310-3"
            }]
          },
          "entry" : [{
            "reference" : "urn:uuid:97704a02-cd01-4415-8848-d674a9475385"
          },
          {
            "reference" : "urn:uuid:02ed6495-4d87-4ef5-bd30-e350aebd370e"
          }]
        },
        {
          "title" : "Medicamentos Prescritos",
          "code" : {
            "coding" : [{
              "system" : "http://loinc.org",
              "code" : "57828-6"
            }]
          },
          "entry" : [{
            "reference" : "urn:uuid:44b8028b-6005-45d2-9ea7-bbc2d6e76c26"
          },
          {
            "reference" : "urn:uuid:7e4ff9a3-b0b0-44f9-be0e-c4a18a754b1e"
          },
          {
            "reference" : "urn:uuid:fce2b352-aeb8-4bc9-8932-4171ff2afe61"
          }]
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
          "value" : "700004841233002"
        }
      },
      "performer" : [{
        "actor" : {
          "reference" : "urn:uuid:f08edf47-df0b-41a9-8786-95dca79bb399"
        }
      }],
      "authorizingPrescription" : [{
        "id" : "out-of-rnds",
        "reference" : "urn:uuid:44b8028b-6005-45d2-9ea7-bbc2d6e76c26"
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
          "value" : "700004841233002"
        }
      },
      "performer" : [{
        "actor" : {
          "reference" : "urn:uuid:f08edf47-df0b-41a9-8786-95dca79bb399"
        }
      }],
      "authorizingPrescription" : [{
        "id" : "out-of-rnds",
        "reference" : "urn:uuid:7e4ff9a3-b0b0-44f9-be0e-c4a18a754b1e"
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
          "value" : "700004841233002"
        }
      },
      "performer" : [{
        "actor" : {
          "reference" : "urn:uuid:9183a5c1-0e16-4fdd-bf96-f0d46dd973df"
        }
      }],
      "authorizingPrescription" : [{
        "id" : "out-of-rnds",
        "reference" : "urn:uuid:fce2b352-aeb8-4bc9-8932-4171ff2afe61"
      }],
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDispensacaoRealizada",
          "code" : "not-dispensed"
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
      }],
      "note" : [{
        "text" : "Atendida parcialmente por falta do medicamento no estoque."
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
          "code" : "322230"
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
        "value" : "98634532625"
      }],
      "active" : true
    }
  },
  {
    "fullUrl" : "urn:uuid:9183a5c1-0e16-4fdd-bf96-f0d46dd973df",
    "resource" : {
      "resourceType" : "PractitionerRole",
      "id" : "9183a5c1-0e16-4fdd-bf96-f0d46dd973df",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSLotacaoProfissional"]
      },
      "active" : true,
      "practitioner" : {
        "reference" : "urn:uuid:5407907c-50c2-43de-b190-d86dbc655491"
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
    "fullUrl" : "urn:uuid:5407907c-50c2-43de-b190-d86dbc655491",
    "resource" : {
      "resourceType" : "Practitioner",
      "id" : "5407907c-50c2-43de-b190-d86dbc655491",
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
  },
  {
    "fullUrl" : "urn:uuid:97704a02-cd01-4415-8848-d674a9475385",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "97704a02-cd01-4415-8848-d674a9475385",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "code" : "I10"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "700004841233002"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:02ed6495-4d87-4ef5-bd30-e350aebd370e",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "02ed6495-4d87-4ef5-bd30-e350aebd370e",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCIAP2",
          "code" : "L18"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "700004841233002"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:44b8028b-6005-45d2-9ea7-bbc2d6e76c26",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "44b8028b-6005-45d2-9ea7-bbc2d6e76c26",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSPrescricaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
        "value" : "ec918ffe-23e1-42bc-8eb4-5f32fc6200d7"
      }],
      "status" : "active",
      "intent" : "order",
      "category" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      }],
      "medicationReference" : {
        "reference" : "urn:uuid:56efbacd-8f3d-417a-b870-57be181cecc3"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "700004841233002"
        }
      },
      "authoredOn" : "2026-06-15T16:29:18.226-03:00",
      "requester" : {
        "reference" : "urn:uuid:2bf69a6c-643d-45eb-8e23-9d8e9450fc0c"
      },
      "groupIdentifier" : {
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061",
        "value" : "ae2f417f-963d-460a-ab7a-68d7285cb5c3"
      },
      "dosageInstruction" : [{
        "text" : "Posologia: 1 comprimido, pela noite.",
        "timing" : {
          "repeat" : {
            "count" : 1,
            "countMax" : 10,
            "frequency" : 1,
            "when" : ["NIGHT"]
          }
        },
        "route" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao",
            "code" : "10907"
          }]
        },
        "doseAndRate" : [{
          "doseQuantity" : {
            "value" : 1.0,
            "unit" : "Comprimido",
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
            "code" : "19"
          }
        }]
      }],
      "dispenseRequest" : {
        "validityPeriod" : {
          "start" : "2026-06-15T00:00:00Z",
          "end" : "2026-06-24T00:00:00Z"
        },
        "quantity" : {
          "value" : 10
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:56efbacd-8f3d-417a-b870-57be181cecc3",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "56efbacd-8f3d-417a-b870-57be181cecc3",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil24441574805"
        }]
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:7e4ff9a3-b0b0-44f9-be0e-c4a18a754b1e",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "7e4ff9a3-b0b0-44f9-be0e-c4a18a754b1e",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSPrescricaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
        "value" : "5923026f-c64b-42b7-81b8-c282c7822828"
      }],
      "status" : "active",
      "intent" : "order",
      "category" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      }],
      "medicationReference" : {
        "reference" : "urn:uuid:12488d06-405a-4cc7-b9d7-f0c533d55ebe"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "700004841233002"
        }
      },
      "authoredOn" : "2026-06-15T07:21:52.321-03:00",
      "requester" : {
        "reference" : "urn:uuid:2bf69a6c-643d-45eb-8e23-9d8e9450fc0c"
      },
      "groupIdentifier" : {
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061",
        "value" : "ae2f417f-963d-460a-ab7a-68d7285cb5c3"
      },
      "dosageInstruction" : [{
        "text" : "Posologia: 1 comprimido, a cada 12 horas.",
        "timing" : {
          "repeat" : {
            "count" : 1,
            "countMax" : 10,
            "frequency" : 1
          }
        },
        "route" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao",
            "code" : "10907"
          }]
        },
        "doseAndRate" : [{
          "doseQuantity" : {
            "value" : 1.0,
            "unit" : "Comprimido",
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
            "code" : "19"
          }
        }]
      }],
      "dispenseRequest" : {
        "validityPeriod" : {
          "start" : "2026-06-15T00:00:00Z",
          "end" : "2026-06-19T00:00:00Z"
        },
        "quantity" : {
          "value" : 10
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:12488d06-405a-4cc7-b9d7-f0c533d55ebe",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "12488d06-405a-4cc7-b9d7-f0c533d55ebe",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil27983500460"
        }]
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:fce2b352-aeb8-4bc9-8932-4171ff2afe61",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "fce2b352-aeb8-4bc9-8932-4171ff2afe61",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSPrescricaoMedicamento"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/prescription-item-id",
        "value" : "5923026f-c64b-42b7-81b8-c282c63546"
      }],
      "status" : "active",
      "intent" : "order",
      "category" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code" : "community"
        }]
      }],
      "medicationReference" : {
        "reference" : "urn:uuid:6484142c-733d-4354-863d-3777d88e8c74"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "700004841233002"
        }
      },
      "authoredOn" : "2026-06-15T07:21:52.321-03:00",
      "requester" : {
        "reference" : "urn:uuid:2bf69a6c-643d-45eb-8e23-9d8e9450fc0c"
      },
      "groupIdentifier" : {
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-3061",
        "value" : "ae2f417f-963d-460a-ab7a-68d7285cb5c3"
      },
      "dosageInstruction" : [{
        "text" : "Posologia: 1 comprimido, a cada 6 horas.",
        "patientInstruction" : "SE DOR OU FEBRE.",
        "timing" : {
          "repeat" : {
            "count" : 1,
            "countMax" : 20,
            "frequency" : 1
          }
        },
        "route" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao",
            "code" : "10907"
          }]
        },
        "doseAndRate" : [{
          "doseQuantity" : {
            "value" : 1.0,
            "unit" : "Comprimido",
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
            "code" : "19"
          }
        }]
      }],
      "dispenseRequest" : {
        "validityPeriod" : {
          "start" : "2026-06-15T00:00:00Z",
          "end" : "2026-06-19T00:00:00Z"
        },
        "quantity" : {
          "value" : 10
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:6484142c-733d-4354-863d-3777d88e8c74",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "6484142c-733d-4354-863d-3777d88e8c74",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmVMP",
          "code" : "@brasil20832536006"
        }]
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "19"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:2bf69a6c-643d-45eb-8e23-9d8e9450fc0c",
    "resource" : {
      "resourceType" : "PractitionerRole",
      "id" : "2bf69a6c-643d-45eb-8e23-9d8e9450fc0c",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSLotacaoProfissional"]
      },
      "active" : true,
      "practitioner" : {
        "reference" : "urn:uuid:dadef999-5891-43b7-82db-ebfe5a2ea78a"
      },
      "organization" : {
        "reference" : "urn:uuid:4439b818-0c91-4a6a-b67c-3956448b48bc"
      },
      "code" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
          "code" : "225142"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:dadef999-5891-43b7-82db-ebfe5a2ea78a",
    "resource" : {
      "resourceType" : "Practitioner",
      "id" : "dadef999-5891-43b7-82db-ebfe5a2ea78a",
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
        "value" : "05507028141"
      },
      {
        "type" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code" : "MD"
          }]
        },
        "system" : "https://saude.gov.br/sid/crm-df",
        "value" : "31248"
      }],
      "active" : true
    }
  },
  {
    "fullUrl" : "urn:uuid:4439b818-0c91-4a6a-b67c-3956448b48bc",
    "resource" : {
      "resourceType" : "Organization",
      "id" : "4439b818-0c91-4a6a-b67c-3956448b48bc",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/RNDSEstabelecimentoSaude"]
      },
      "identifier" : [{
        "system" : "https://saude.gov.br/sid/cnes",
        "value" : "2492555"
      }],
      "active" : true
    }
  }]
}

```
