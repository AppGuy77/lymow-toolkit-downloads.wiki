🌐 [🇬🇧 English](Install-Northflank) · [🇳🇱 Nederlands](Install-Northflank-nl) · [🇩🇪 Deutsch](Install-Northflank-de) · [🇫🇷 Français](Install-Northflank-fr) · [🇪🇸 Español](Install-Northflank-es) · [🇩🇰 Dansk](Install-Northflank-da) · [🇫🇮 Suomi](Install-Northflank-fi) · [🇸🇪 Svenska](Install-Northflank-sv) · [🇨🇿 Čeština](Install-Northflank-cs) · [🇸🇰 Slovenčina](Install-Northflank-sk) · [🇭🇺 Magyar](Install-Northflank-hu) · [🇪🇪 Eesti](Install-Northflank-et) · [🇱🇻 Latviešu](Install-Northflank-lv) · [🇱🇹 Lietuvių](Install-Northflank-lt) · [🇮🇹 Italiano](Install-Northflank-it) · [🇵🇹 Português](Install-Northflank-pt) · [🇨🇳 简体中文](Install-Northflank-zh) · [🇵🇱 Polski](Install-Northflank-pl) · [🇭🇷 Hrvatski](Install-Northflank-hr) · [🇸🇮 Slovenščina](Install-Northflank-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Install-Northflank-ms) · [🇮🇳 தமிழ்](Install-Northflank-ta)

# Kjør Toolkit på nett (Northflank)

Ingen datamaskin som står på? Toolkit kan kjøre på **Northflank**, en nettbasert vertstjeneste, på den gratis
planen **Developer Sandbox**. Du åpner det fra hvilken som helst nettleser og fra telefonen, hjemme og borte.

**Du trenger:** Lymow-kontoen din, et kreditt- eller debetkort (Northflank bruker det bare til å bekrefte kontoen din) og omtrent
15 minutter. Gjør trinnene i rekkefølge — hvert bilde viser skjermen for det trinnet.

## A. Opprett Northflank-kontoen din

**Trinn 1.** Gå til **[northflank.com](https://northflank.com)** og trykk **Sign up**. Velg **Google**, **GitHub** eller
**Sign up with email**.

![Step 1](images/northflank/nf-01.png)

**Trinn 2.** Skriv inn et **Username**, kryss av for **I agree to the Terms of Service and the Privacy Policy**, og trykk
**Continue**.

![Step 2](images/northflank/nf-02.png)

**Trinn 3.** Under **Choose a plan** klikker du **Developer Sandbox** (Free platform plan).

![Step 3](images/northflank/nf-03.png)

**Trinn 4.** Sjekk at **Developer Sandbox** har blå ramme — ikke **Pay as you go** — og trykk **Continue**.

![Step 4](images/northflank/nf-04.png)

## B. Fjern det tomme startprosjektet

Northflank lager et tomt prosjekt som heter **Default**, og ber deg rulle ut noe i det. Ikke rull ut noe
der: gratisplanen tillater bare ett prosjekt, og malen i del D lager Toolkits eget.

**Trinn 5.** På **Welcome to your new project** trykker du **⋯** (øverst til høyre) og velger **Delete project**.

![Step 5](images/northflank/nf-05.png)

**Trinn 6.** Trykk **Delete project**.

![Step 6](images/northflank/nf-06.png)

**Trinn 7.** Skriv **Default** og trykk **Delete**.

![Step 7](images/northflank/nf-07.png)

## C. Legg til kortet ditt

**Trinn 8.** I menyen til venstre åpner du **Billing → Payment methods** og trykker **Add new card**.

![Step 8](images/northflank/nf-08.png)

**Trinn 9.** Fyll inn kortet ditt og trykk **Add card**. **Current plan** må vise **Developer Sandbox**.

![Step 9](images/northflank/nf-09.png)

**Trinn 10.** Kortet ditt står nå på listen.

![Step 10](images/northflank/nf-10.png)

## D. Installer Toolkit med malen

**Trinn 11.** I menyen til venstre åpner du **Templates → Templates** og trykker **Create template**.

![Step 11](images/northflank/nf-11.png)

**Trinn 12.** Gi den navnet **Toolkit**, la **Enable GitOps** være av, velg **Project** og trykk **Continue**.

![Step 12](images/northflank/nf-12.png)

**Trinn 13.** Åpne fanen **Code**. Slett alt i kodefeltet (**Ctrl+A**, deretter **Delete**). Åpne regionen din
i listen nedenfor, trykk **kopieringsknappen** øverst til høyre i kodefeltet for den, lim det inn i Northflanks kodefelt
(**Ctrl+V**) og trykk **Create template**.

![Step 13](images/northflank/nf-13.png)

Velg regionen **nærmest deg**:

<details>
<summary><b>USA – sentral</b> &nbsp;<code>us-central</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit US Central",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "us-central",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 9 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>USA – øst</b> &nbsp;<code>us-east1</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit US East",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "us-east1",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 8 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>USA – øst – Ohio</b> &nbsp;<code>us-east-ohio</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit US East Ohio",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "us-east-ohio",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 8 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>USA – vest</b> &nbsp;<code>us-west</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit US West",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "us-west",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 11 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>USA – vest – California</b> &nbsp;<code>us-west-california</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit US West California",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "us-west-california",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 11 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Canada – sentral</b> &nbsp;<code>canada-central</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Canada Central",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "canada-central",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 8 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Sør-Amerika – øst</b> &nbsp;<code>southamerica-east</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit South America East",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "southamerica-east",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 6 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Europa – vest</b> &nbsp;<code>europe-west</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Europe West",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "europe-west",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 3 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Europa – vest – Frankfurt</b> &nbsp;<code>europe-west-frankfurt</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Europe West Frankfurt",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "europe-west-frankfurt",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 2 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Europa – vest – Nederland</b> &nbsp;<code>europe-west-netherlands</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Europe West Netherlands",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "europe-west-netherlands",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 2 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Europa – vest – Zürich</b> &nbsp;<code>europe-west-zurich</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Europe West Zurich",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "europe-west-zurich",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 2 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Afrika – sør</b> &nbsp;<code>africa-south</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Africa South",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "africa-south",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 1 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Asia – øst</b> &nbsp;<code>asia-east</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Asia East",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "asia-east",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 19 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Asia – nordøst</b> &nbsp;<code>asia-northeast</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Asia Northeast",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "asia-northeast",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 18 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Asia – sør – Delhi</b> &nbsp;<code>asia-south-delhi</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Asia South Delhi",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "asia-south-delhi",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "30 21 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Asia – sørøst</b> &nbsp;<code>asia-southeast</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Asia Southeast",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "asia-southeast",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 19 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

<details>
<summary><b>Australia – sørøst</b> &nbsp;<code>australia-southeast</code></summary>

```json
{
  "apiVersion": "v1.2",
  "name": "Lymow Toolkit Australia Southeast",
  "description": "The Lymow Toolkit with its own storage at /app/data, so your password, sign-in and settings survive restarts and updates.",
  "spec": {
    "kind": "Workflow",
    "spec": {
      "type": "sequential",
      "steps": [
        {
          "kind": "Project",
          "updateMode": "create",
          "spec": {
            "name": "Toolkit",
            "region": "australia-southeast",
            "description": "Lymow Toolkit"
          }
        },
        {
          "kind": "Workflow",
          "spec": {
            "type": "sequential",
            "context": {
              "projectId": "toolkit"
            },
            "steps": [
              {
                "kind": "DeploymentService",
                "spec": {
                  "name": "toolkit",
                  "billing": {
                    "deploymentPlan": "nf-compute-20"
                  },
                  "deployment": {
                    "instances": 1,
                    "external": {
                      "imagePath": "ghcr.io/appguy77/lymow-toolkit:latest"
                    }
                  },
                  "ports": [
                    {
                      "name": "web",
                      "internalPort": 8787,
                      "public": true,
                      "protocol": "HTTP"
                    }
                  ]
                }
              },
              {
                "kind": "Volume",
                "spec": {
                  "name": "toolkit-data",
                  "mounts": [
                    {
                      "containerMountPath": "/app/data"
                    }
                  ],
                  "spec": {
                    "storageClassName": "nvme",
                    "storageSize": 6144,
                    "accessMode": "ReadWriteOnce"
                  },
                  "attachedObjects": [
                    {
                      "id": "toolkit",
                      "type": "service"
                    }
                  ]
                }
              },
              {
                "kind": "WorkflowTemplate",
                "spec": {
                  "apiVersion": "v1.2",
                  "name": "toolkit-nightly-update",
                  "description": "Restarts the Toolkit every night at about 3 AM local time, so it runs the newest version.",
                  "options": {
                    "autorun": false,
                    "concurrencyPolicy": "forbid"
                  },
                  "triggers": [
                    {
                      "kind": "cron",
                      "spec": {
                        "cron": "0 17 * * *"
                      }
                    }
                  ],
                  "spec": {
                    "kind": "Workflow",
                    "spec": {
                      "type": "sequential",
                      "context": {
                        "projectId": "toolkit"
                      },
                      "steps": [
                        {
                          "kind": "Action",
                          "spec": {
                            "kind": "Service",
                            "spec": {
                              "type": "restart",
                              "data": {
                                "serviceId": "toolkit"
                              }
                            }
                          }
                        }
                      ]
                    }
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

</details>

**Trinn 14.** På siden til malen trykker du **Run** (øverst til høyre).

![Step 14](images/northflank/nf-14.png)

**Trinn 15.** Trykk **Run** igjen for å starte den.

![Step 15](images/northflank/nf-15.png)

## E. Åpne Toolkit

**Trinn 16.** I menyen til venstre trykker du **Dashboard**. Prosjektet **Toolkit** står oppført i regionen din — klikk på det.

![Step 16](images/northflank/nf-16.png)

**Trinn 17.** Under **Services** ser du **toolkit**. Vent til statusen er **Running** (første oppstart tar et
minutt eller to), og klikk deretter på **toolkit**.

![Step 17](images/northflank/nf-17.png)

**Trinn 18.** Åpne **Networking**. Under **Port will be accessible at**, ved siden av **Public**-adressen (den slutter på
**.code.run**), trykker du ikonet for å åpne lenken. **Lagre denne adressen som bokmerke** — det er Toolkit-en din.

![Step 18](images/northflank/nf-18.png)

**Trinn 19.** Toolkit åpnes. **Opprett app-passordet ditt med en gang** — inntil du gjør det, kan hvem som helst som har adressen,
sette det — og trykk **Angi passord**.

![Step 19](images/northflank/nf-19.png)

**Trinn 20.** Logg inn med Lymow-kontoen din — e-post og passord, eller Google.

**Trinn 21.** Åpne **Innstillinger → Tidssone** og sjekk at den viser din. Tidsplanene kjører etter denne tidssonen.

## F. Telefonen din

**Trinn 22.** Åpne **Innstillinger → Telefontilgang og varsler** i Toolkit, trykk **📱 Vis telefon-QR og fjernlenke** og skann QR-koden med telefonen. Det er den permanente lenken din.

**Trinn 23.** Legg den til på Hjem-skjermen: **iPhone** — Del **⬆️** → **Legg til på Hjem-skjerm**; **Android** — **⋮** →
**Legg til på startskjermen**.

**Trinn 24.** Åpne Toolkit **fra det ikonet**, gå til **Innstillinger → Telefontilgang og varsler**, slå
på varsler og trykk **Send test**.

## Oppdatering

**Oppdateringer installerer seg selv.** Malen setter også opp en arbeidsflyt som heter **toolkit-nightly-update** i
prosjektet ditt: hver natt rundt **kl. 3** etter regionens tid (kl. 4 om sommeren) starter den Toolkit på nytt, som
da kjører den nyeste versjonen, med innstillingene dine beholdt. Toolkit er frakoblet i et minutt eller to mens den starter på nytt.

Vil du ha en ny versjon raskere? Northflank → prosjektet **Toolkit** → **Services** → **toolkit** → **Restart**.

## Greit å vite

- **Kamera:** WiFi-kameraet virker både hjemme og borte *(v2.15.0)*, over klipperens eget WiFi — rett over hjemmenettverket ditt
  når du er hjemme, ellers over internett eller Lymows skyrelé. Kameralinjen sier hvilken: **direkte**,
  **internett** eller **via skyen**. 4G bruker klipperens mobildata.
- **Bluetooth**-funksjoner er ikke tilgjengelige.
- Kjør **én** Toolkit per Lymow-konto. Ikke la en Toolkit hjemme kjøre på samme konto.

## Hvis noe går galt

- **Blir bedt om å opprette et app-passord igjen etter en omstart:** lagringen mangler. Åpne **Templates**, åpne
  malen din og trykk **Run** igjen (trinn 14–15) — det reparerer installasjonen og beholder data som finnes der.
- **Tjenesten starter stadig på nytt av seg selv:** åpne **Logs** for den og send dem med en [feilrapport](Reporting-Bugs-and-Security-nb).
- Alt annet: [Feilsøking](Troubleshooting-nb) og [FAQ](FAQ-nb).
