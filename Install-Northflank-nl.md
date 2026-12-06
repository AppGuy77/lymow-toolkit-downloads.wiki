🌐 [🇬🇧 English](Install-Northflank) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Install-Northflank-de) · [🇫🇷 Français](Install-Northflank-fr) · [🇪🇸 Español](Install-Northflank-es) · [🇩🇰 Dansk](Install-Northflank-da) · [🇫🇮 Suomi](Install-Northflank-fi) · [🇸🇪 Svenska](Install-Northflank-sv) · [🇨🇿 Čeština](Install-Northflank-cs) · [🇸🇰 Slovenčina](Install-Northflank-sk) · [🇭🇺 Magyar](Install-Northflank-hu) · [🇪🇪 Eesti](Install-Northflank-et) · [🇱🇻 Latviešu](Install-Northflank-lv) · [🇱🇹 Lietuvių](Install-Northflank-lt) · [🇮🇹 Italiano](Install-Northflank-it) · [🇵🇹 Português](Install-Northflank-pt) · [🇨🇳 简体中文](Install-Northflank-zh) · [🇵🇱 Polski](Install-Northflank-pl) · [🇭🇷 Hrvatski](Install-Northflank-hr) · [🇸🇮 Slovenščina](Install-Northflank-sl) · [🇳🇴 Norsk bokmål](Install-Northflank-nb) · [🇲🇾 Bahasa Melayu](Install-Northflank-ms) · [🇮🇳 தமிழ்](Install-Northflank-ta)

# De Toolkit online draaien (Northflank)

Geen computer die aan blijft? De Toolkit kan draaien op **Northflank**, een online hostingdienst, met het gratis
abonnement **Developer Sandbox**. Je opent hem vanuit elke browser en vanaf je telefoon, thuis en onderweg.

**Je hebt nodig:** je Lymow-account, een creditcard of betaalpas (Northflank gebruikt die alleen om je account te verifiëren) en ongeveer
15 minuten. Doe de stappen op volgorde — elke afbeelding toont het scherm van die stap.

## A. Maak je Northflank-account

**Stap 1.** Ga naar **[northflank.com](https://northflank.com)** en druk op **Sign up**. Kies **Google**, **GitHub** of
**Sign up with email**.

![Step 1](images/northflank/nf-01.png)

**Stap 2.** Vul een **Username** in, vink **I agree to the Terms of Service and the Privacy Policy** aan en druk op
**Continue**.

![Step 2](images/northflank/nf-02.png)

**Stap 3.** Klik onder **Choose a plan** op **Developer Sandbox** (Free platform plan).

![Step 3](images/northflank/nf-03.png)

**Stap 4.** Controleer dat **Developer Sandbox** blauw omlijnd is — niet **Pay as you go** — en druk op **Continue**.

![Step 4](images/northflank/nf-04.png)

## B. Verwijder het lege startproject

Northflank maakt een leeg project met de naam **Default** en vraagt je er iets in te deployen. Deploy daar niets:
het gratis abonnement staat maar één project toe, en het sjabloon in deel D maakt het eigen project van de Toolkit.

**Stap 5.** Druk op **Welcome to your new project** op **⋯** (rechtsboven) en kies **Delete project**.

![Step 5](images/northflank/nf-05.png)

**Stap 6.** Druk op **Delete project**.

![Step 6](images/northflank/nf-06.png)

**Stap 7.** Typ **Default** en druk op **Delete**.

![Step 7](images/northflank/nf-07.png)

## C. Voeg je kaart toe

**Stap 8.** Open in het linkermenu **Billing → Payment methods** en druk op **Add new card**.

![Step 8](images/northflank/nf-08.png)

**Stap 9.** Vul je kaartgegevens in en druk op **Add card**. Bij **Current plan** moet **Developer Sandbox** staan.

![Step 9](images/northflank/nf-09.png)

**Stap 10.** Je kaart staat nu in de lijst.

![Step 10](images/northflank/nf-10.png)

## D. Installeer de Toolkit met het sjabloon

**Stap 11.** Open in het linkermenu **Templates → Templates** en druk op **Create template**.

![Step 11](images/northflank/nf-11.png)

**Stap 12.** Noem het **Toolkit**, laat **Enable GitOps** uit, kies **Project** en druk op **Continue**.

![Step 12](images/northflank/nf-12.png)

**Stap 13.** Open het tabblad **Code**. Verwijder alles in het codevak (**Ctrl+A**, daarna **Delete**). Open je regio
in de lijst hieronder, druk op de **kopieerknop** rechtsboven in het codevak ervan, plak het in het codevak van Northflank
(**Ctrl+V**) en druk op **Create template**.

![Step 13](images/northflank/nf-13.png)

Kies de regio die **het dichtst bij jou** ligt:

<details>
<summary><b>VS - Centraal</b> &nbsp;<code>us-central</code></summary>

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
<summary><b>VS - Oost</b> &nbsp;<code>us-east1</code></summary>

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
<summary><b>VS - Oost - Ohio</b> &nbsp;<code>us-east-ohio</code></summary>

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
<summary><b>VS - West</b> &nbsp;<code>us-west</code></summary>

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
<summary><b>VS - West - Californië</b> &nbsp;<code>us-west-california</code></summary>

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
<summary><b>Canada - Centraal</b> &nbsp;<code>canada-central</code></summary>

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
<summary><b>Zuid-Amerika - Oost</b> &nbsp;<code>southamerica-east</code></summary>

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
<summary><b>Europa - West</b> &nbsp;<code>europe-west</code></summary>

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
<summary><b>Europa - West - Frankfurt</b> &nbsp;<code>europe-west-frankfurt</code></summary>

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
<summary><b>Europa - West - Nederland</b> &nbsp;<code>europe-west-netherlands</code></summary>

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
<summary><b>Europa - West - Zürich</b> &nbsp;<code>europe-west-zurich</code></summary>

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
<summary><b>Afrika - Zuid</b> &nbsp;<code>africa-south</code></summary>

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
<summary><b>Azië - Oost</b> &nbsp;<code>asia-east</code></summary>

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
<summary><b>Azië - Noordoost</b> &nbsp;<code>asia-northeast</code></summary>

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
<summary><b>Azië - Zuid - Delhi</b> &nbsp;<code>asia-south-delhi</code></summary>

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
<summary><b>Azië - Zuidoost</b> &nbsp;<code>asia-southeast</code></summary>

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
<summary><b>Australië - Zuidoost</b> &nbsp;<code>australia-southeast</code></summary>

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

**Stap 14.** Druk op de pagina van het sjabloon op **Run** (rechtsboven).

![Step 14](images/northflank/nf-14.png)

**Stap 15.** Druk nogmaals op **Run** om het te starten.

![Step 15](images/northflank/nf-15.png)

## E. Open je Toolkit

**Stap 16.** Druk in het linkermenu op **Dashboard**. Het project **Toolkit** staat in je regio in de lijst — klik erop.

![Step 16](images/northflank/nf-16.png)

**Stap 17.** Onder **Services** zie je **toolkit**. Wacht tot de status **Running** is (de eerste start duurt een
minuut of twee) en klik dan op **toolkit**.

![Step 17](images/northflank/nf-17.png)

**Stap 18.** Open **Networking**. Druk onder **Port will be accessible at**, naast het adres **Public** (het eindigt op
**.code.run**), op het pictogram om de link te openen. **Zet dit adres bij je bladwijzers** — dit is je Toolkit.

![Step 18](images/northflank/nf-18.png)

**Stap 19.** De Toolkit opent. **Maak meteen je app-wachtwoord** — tot je dat doet, kan iedereen met het adres
het instellen — en druk op **Wachtwoord instellen**.

![Step 19](images/northflank/nf-19.png)

**Stap 20.** Log in met je Lymow-account — e-mailadres en wachtwoord, of Google.

**Stap 21.** Open **Instellingen → Tijdzone** en controleer dat die van jou wordt getoond. Schema's lopen op deze tijdzone.

## F. Je telefoon

**Stap 22.** Open in de Toolkit **Instellingen → Telefoontoegang & meldingen**, druk op **📱 QR & link voor je telefoon tonen** en scan de QR-code met je telefoon. Dit is je permanente link.

**Stap 23.** Zet hem op je beginscherm: **iPhone** — Delen **⬆️** → **Zet op beginscherm**; **Android** — **⋮** →
**Toevoegen aan startscherm**.

**Stap 24.** Open de Toolkit **via dat pictogram**, ga naar **Instellingen → Telefoontoegang & meldingen**, zet
meldingen aan en druk op **Test sturen**.

## Bijwerken

**Updates installeren zichzelf.** Het sjabloon zet in je project ook een workflow op met de naam **toolkit-nightly-update**:
elke nacht rond **3 uur** in de tijd van je regio (4 uur tijdens de zomertijd) herstart die de Toolkit, die
daarna op de nieuwste versie draait, met behoud van je instellingen. De Toolkit is een minuut of twee offline tijdens de herstart.

Wil je een nieuwe versie eerder? Northflank → project **Toolkit** → **Services** → **toolkit** → **Restart**.

## Goed om te weten

- **Camera:** de WiFi-camera werkt thuis en buitenshuis *(v2.15.0)*, via de eigen WiFi van de maaier — rechtstreeks over je thuisnetwerk
  als je thuis bent, anders via internet of de cloudrelay van Lymow. De cameraregel laat zien welke: **direct**,
  **internet** of **via de cloud**. 4G gebruikt de mobiele data van de maaier.
- **Bluetooth**-functies zijn niet beschikbaar.
- Draai **één** Toolkit per Lymow-account. Laat thuis geen Toolkit op hetzelfde account draaien.

## Als er iets misgaat

- **Na een herstart wordt opnieuw gevraagd een app-wachtwoord te maken:** de opslag ontbreekt. Open **Templates**, open je
  sjabloon en druk nogmaals op **Run** (stappen 14–15) — dat repareert de installatie en bewaart alle gegevens die er zijn.
- **De service herstart steeds vanzelf:** open de **Logs** ervan en stuur ze mee met een [bugmelding](Reporting-Bugs-and-Security-nl).
- Al het andere: [Problemen oplossen](Troubleshooting-nl) en [FAQ](FAQ-nl).
