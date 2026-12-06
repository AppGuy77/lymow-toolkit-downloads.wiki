🌐 [🇬🇧 English](Install-Northflank) · [🇳🇱 Nederlands](Install-Northflank-nl) · [🇩🇪 Deutsch](Install-Northflank-de) · [🇫🇷 Français](Install-Northflank-fr) · [🇪🇸 Español](Install-Northflank-es) · [🇩🇰 Dansk](Install-Northflank-da) · [🇫🇮 Suomi](Install-Northflank-fi) · [🇸🇪 Svenska](Install-Northflank-sv) · [🇨🇿 Čeština](Install-Northflank-cs) · [🇸🇰 Slovenčina](Install-Northflank-sk) · [🇭🇺 Magyar](Install-Northflank-hu) · [🇪🇪 Eesti](Install-Northflank-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Install-Northflank-lt) · [🇮🇹 Italiano](Install-Northflank-it) · [🇵🇹 Português](Install-Northflank-pt) · [🇨🇳 简体中文](Install-Northflank-zh) · [🇵🇱 Polski](Install-Northflank-pl) · [🇭🇷 Hrvatski](Install-Northflank-hr) · [🇸🇮 Slovenščina](Install-Northflank-sl) · [🇳🇴 Norsk bokmål](Install-Northflank-nb) · [🇲🇾 Bahasa Melayu](Install-Northflank-ms) · [🇮🇳 தமிழ்](Install-Northflank-ta)

# Palaidiet Toolkit tiešsaistē (Northflank)

Nav datora, kas paliek ieslēgts? Toolkit var darboties **Northflank** — tiešsaistes mitināšanas pakalpojumā — tā bezmaksas
**Developer Sandbox** plānā. Jūs to atverat no jebkura pārlūka un no sava tālruņa, mājās un ārpus tām.

**Jums vajadzīgs:** jūsu Lymow konts, kredītkarte vai debetkarte (Northflank to izmanto tikai jūsu konta pārbaudei) un apmēram
15 minūtes. Veiciet soļus pēc kārtas — katrs attēls rāda attiecīgā soļa ekrānu.

## A. Izveidojiet savu Northflank kontu

**1. solis.** Dodieties uz **[northflank.com](https://northflank.com)** un nospiediet **Sign up**. Izvēlieties **Google**, **GitHub** vai
**Sign up with email**.

![Step 1](images/northflank/nf-01.png)

**2. solis.** Ievadiet **Username** (lietotājvārdu), atzīmējiet **I agree to the Terms of Service and the Privacy Policy** un nospiediet
**Continue**.

![Step 2](images/northflank/nf-02.png)

**3. solis.** Sadaļā **Choose a plan** noklikšķiniet uz **Developer Sandbox** (bezmaksas platformas plāns).

![Step 3](images/northflank/nf-03.png)

**4. solis.** Pārbaudiet, vai ar zilu rāmi ir iezīmēts **Developer Sandbox** — nevis **Pay as you go** — un nospiediet **Continue**.

![Step 4](images/northflank/nf-04.png)

## B. Noņemiet tukšo sākuma projektu

Northflank izveido tukšu projektu ar nosaukumu **Default** un aicina jūs tajā kaut ko izvietot. Neizvietojiet tur neko:
bezmaksas plāns atļauj tikai vienu projektu, un D daļas veidne izveido Toolkit savu projektu.

**5. solis.** Lapā **Welcome to your new project** nospiediet **⋯** (augšējā labajā stūrī) un izvēlieties **Delete project**.

![Step 5](images/northflank/nf-05.png)

**6. solis.** Nospiediet **Delete project**.

![Step 6](images/northflank/nf-06.png)

**7. solis.** Ierakstiet **Default** un nospiediet **Delete**.

![Step 7](images/northflank/nf-07.png)

## C. Pievienojiet savu karti

**8. solis.** Kreisajā izvēlnē atveriet **Billing → Payment methods** un nospiediet **Add new card**.

![Step 8](images/northflank/nf-08.png)

**9. solis.** Ievadiet savas kartes datus un nospiediet **Add card**. Pie **Current plan** jābūt norādītam **Developer Sandbox**.

![Step 9](images/northflank/nf-09.png)

**10. solis.** Jūsu karte tagad ir sarakstā.

![Step 10](images/northflank/nf-10.png)

## D. Instalējiet Toolkit ar veidni

**11. solis.** Kreisajā izvēlnē atveriet **Templates → Templates** un nospiediet **Create template**.

![Step 11](images/northflank/nf-11.png)

**12. solis.** Nosauciet to **Toolkit**, atstājiet **Enable GitOps** izslēgtu, izvēlieties **Project** un nospiediet **Continue**.

![Step 12](images/northflank/nf-12.png)

**13. solis.** Atveriet cilni **Code**. Izdzēsiet visu koda lodziņā (**Ctrl+A**, pēc tam **Delete**). Atveriet savu reģionu
zemāk esošajā sarakstā, nospiediet **kopēšanas pogu** tā koda lodziņa augšējā labajā stūrī, ielīmējiet saturu Northflank koda lodziņā
(**Ctrl+V**) un nospiediet **Create template**.

![Step 13](images/northflank/nf-13.png)

Izvēlieties reģionu, kas ir **vistuvāk jums**:

<details>
<summary><b>ASV - Centrs</b> &nbsp;<code>us-central</code></summary>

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
<summary><b>ASV - Austrumi</b> &nbsp;<code>us-east1</code></summary>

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
<summary><b>ASV - Austrumi - Ohaio</b> &nbsp;<code>us-east-ohio</code></summary>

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
<summary><b>ASV - Rietumi</b> &nbsp;<code>us-west</code></summary>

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
<summary><b>ASV - Rietumi - Kalifornija</b> &nbsp;<code>us-west-california</code></summary>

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
<summary><b>Kanāda - Centrs</b> &nbsp;<code>canada-central</code></summary>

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
<summary><b>Dienvidamerika - Austrumi</b> &nbsp;<code>southamerica-east</code></summary>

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
<summary><b>Eiropa - Rietumi</b> &nbsp;<code>europe-west</code></summary>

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
<summary><b>Eiropa - Rietumi - Frankfurte</b> &nbsp;<code>europe-west-frankfurt</code></summary>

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
<summary><b>Eiropa - Rietumi - Nīderlande</b> &nbsp;<code>europe-west-netherlands</code></summary>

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
<summary><b>Eiropa - Rietumi - Cīrihe</b> &nbsp;<code>europe-west-zurich</code></summary>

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
<summary><b>Āfrika - Dienvidi</b> &nbsp;<code>africa-south</code></summary>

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
<summary><b>Āzija - Austrumi</b> &nbsp;<code>asia-east</code></summary>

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
<summary><b>Āzija - Ziemeļaustrumi</b> &nbsp;<code>asia-northeast</code></summary>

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
<summary><b>Āzija - Dienvidi - Deli</b> &nbsp;<code>asia-south-delhi</code></summary>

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
<summary><b>Āzija - Dienvidaustrumi</b> &nbsp;<code>asia-southeast</code></summary>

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
<summary><b>Austrālija - Dienvidaustrumi</b> &nbsp;<code>australia-southeast</code></summary>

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

**14. solis.** Veidnes lapā nospiediet **Run** (augšējā labajā stūrī).

![Step 14](images/northflank/nf-14.png)

**15. solis.** Nospiediet **Run** vēlreiz, lai to palaistu.

![Step 15](images/northflank/nf-15.png)

## E. Atveriet savu Toolkit

**16. solis.** Kreisajā izvēlnē nospiediet **Dashboard**. Projekts **Toolkit** ir redzams jūsu reģionā — noklikšķiniet uz tā.

![Step 16](images/northflank/nf-16.png)

**17. solis.** Sadaļā **Services** redzams **toolkit**. Pagaidiet, līdz tā statuss ir **Running** (pirmā palaišana aizņem
minūti vai divas), pēc tam noklikšķiniet uz **toolkit**.

![Step 17](images/northflank/nf-17.png)

**18. solis.** Atveriet **Networking**. Sadaļā **Port will be accessible at** blakus **Public** adresei (tā beidzas ar
**.code.run**) nospiediet saites atvēršanas ikonu. **Saglabājiet šo adresi grāmatzīmēs** — tas ir jūsu Toolkit.

![Step 18](images/northflank/nf-18.png)

**19. solis.** Atveras Toolkit. **Uzreiz izveidojiet savu lietotnes paroli** — kamēr tas nav izdarīts, to varētu iestatīt ikviens,
kam ir šī adrese — un nospiediet **Iestatīt paroli**.

![Step 19](images/northflank/nf-19.png)

**20. solis.** Pierakstieties ar savu Lymow kontu — ar e-pastu un paroli vai ar Google.

**21. solis.** Atveriet **Iestatījumi → Laika josla** un pārbaudiet, vai tur ir norādīta jūsu josla. Grafiki darbojas pēc šīs laika joslas.

## F. Jūsu tālrunis

**22. solis.** Toolkit atveriet **Iestatījumi → Tālruņa piekļuve un paziņojumi**, nospiediet **📱 Rādīt tālruņa QR un attālo saiti** un noskenējiet QR kodu ar savu tālruni. Tā ir jūsu pastāvīgā saite.

**23. solis.** Pievienojiet to sākuma ekrānam: **iPhone** — Kopīgot **⬆️** → **Pievienot sākuma ekrānam**; **Android** — **⋮** →
**Pievienot sākuma ekrānam**.

**24. solis.** Atveriet Toolkit **no šīs ikonas**, dodieties uz **Iestatījumi → Tālruņa piekļuve un paziņojumi**, ieslēdziet
paziņojumus un nospiediet **Sūtīt testu**.

## Atjaunināšana

**Atjauninājumi instalējas paši.** Veidne jūsu projektā izveido arī darbplūsmu ar nosaukumu **toolkit-nightly-update**:
katru nakti ap **plkst. 3** pēc jūsu reģiona laika (vasaras laikā plkst. 4) tā pārstartē Toolkit, kas pēc tam
darbojas ar jaunāko versiju, saglabājot jūsu iestatījumus. Pārstartēšanas laikā Toolkit minūti vai divas nav pieejams.

Vēlaties jauno versiju ātrāk? Northflank → projekts **Toolkit** → **Services** → **toolkit** → **Restart**.

## Noderīgi zināt

- **Kamera:** WiFi kamera darbojas gan mājās, gan ārpus tām *(v2.15.0)*, caur pļāvēja paša WiFi — tieši pa jūsu mājas
  tīklu, kad esat mājās, citādi caur internetu vai Lymow mākoņa retranslatoru. Kameras rindā redzams, kurš veids: **tieši**,
  **internets** vai **caur mākoni**. 4G izmanto pļāvēja mobilos datus.
- **Bluetooth** funkcijas nav pieejamas.
- Darbiniet **vienu** Toolkit uz katru Lymow kontu. Neatstājiet mājās darbojamies Toolkit ar to pašu kontu.

## Ja kaut kas noiet greizi

- **Pēc pārstartēšanas atkal tiek prasīts izveidot lietotnes paroli:** trūkst krātuves. Atveriet **Templates**, atveriet savu
  veidni un nospiediet **Run** vēlreiz (14.–15. solis) — tas salabo instalāciju un saglabā visus tur esošos datus.
- **Pakalpojums pats atkal un atkal pārstartējas:** atveriet tā **Logs** un nosūtiet tos kopā ar [kļūdas ziņojumu](Reporting-Bugs-and-Security-lv).
- Viss pārējais: [Problēmu novēršana](Troubleshooting-lv) un [BUJ](FAQ-lv).
