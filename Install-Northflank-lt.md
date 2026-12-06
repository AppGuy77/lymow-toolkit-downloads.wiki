🌐 [🇬🇧 English](Install-Northflank) · [🇳🇱 Nederlands](Install-Northflank-nl) · [🇩🇪 Deutsch](Install-Northflank-de) · [🇫🇷 Français](Install-Northflank-fr) · [🇪🇸 Español](Install-Northflank-es) · [🇩🇰 Dansk](Install-Northflank-da) · [🇫🇮 Suomi](Install-Northflank-fi) · [🇸🇪 Svenska](Install-Northflank-sv) · [🇨🇿 Čeština](Install-Northflank-cs) · [🇸🇰 Slovenčina](Install-Northflank-sk) · [🇭🇺 Magyar](Install-Northflank-hu) · [🇪🇪 Eesti](Install-Northflank-et) · [🇱🇻 Latviešu](Install-Northflank-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Install-Northflank-it) · [🇵🇹 Português](Install-Northflank-pt) · [🇨🇳 简体中文](Install-Northflank-zh) · [🇵🇱 Polski](Install-Northflank-pl) · [🇭🇷 Hrvatski](Install-Northflank-hr) · [🇸🇮 Slovenščina](Install-Northflank-sl) · [🇳🇴 Norsk bokmål](Install-Northflank-nb) · [🇲🇾 Bahasa Melayu](Install-Northflank-ms) · [🇮🇳 தமிழ்](Install-Northflank-ta)

# Toolkit paleidimas internete (Northflank)

Neturite nuolat įjungto kompiuterio? Toolkit gali veikti **Northflank** — internetinėje prieglobos paslaugoje — pagal jos nemokamą
**Developer Sandbox** planą. Jį atidarote iš bet kurios naršyklės ir iš telefono, namuose ir ne namuose.

**Jums reikės:** savo Lymow paskyros, kredito ar debeto kortelės (Northflank ją naudoja tik paskyrai patvirtinti) ir maždaug
15 minučių. Atlikite žingsnius iš eilės — kiekviena nuotrauka rodo to žingsnio ekraną.

## A. Susikurkite Northflank paskyrą

**1 žingsnis.** Eikite į **[northflank.com](https://northflank.com)** ir spauskite **Sign up**. Pasirinkite **Google**, **GitHub** arba
**Sign up with email**.

![Step 1](images/northflank/nf-01.png)

**2 žingsnis.** Įveskite **Username** (naudotojo vardą), pažymėkite **I agree to the Terms of Service and the Privacy Policy** ir spauskite
**Continue**.

![Step 2](images/northflank/nf-02.png)

**3 žingsnis.** Skiltyje **Choose a plan** spustelėkite **Developer Sandbox** (nemokamas platformos planas).

![Step 3](images/northflank/nf-03.png)

**4 žingsnis.** Patikrinkite, kad mėlynai apvestas būtų **Developer Sandbox** — ne **Pay as you go** — ir spauskite **Continue**.

![Step 4](images/northflank/nf-04.png)

## B. Pašalinkite tuščią pradinį projektą

Northflank sukuria tuščią projektą pavadinimu **Default** ir prašo jame ką nors įdiegti. Nieko ten nediekite:
nemokamas planas leidžia tik vieną projektą, o D dalies šablonas sukuria paties Toolkit projektą.

**5 žingsnis.** Ekrane **Welcome to your new project** spauskite **⋯** (viršuje dešinėje) ir pasirinkite **Delete project**.

![Step 5](images/northflank/nf-05.png)

**6 žingsnis.** Spauskite **Delete project**.

![Step 6](images/northflank/nf-06.png)

**7 žingsnis.** Įveskite **Default** ir spauskite **Delete**.

![Step 7](images/northflank/nf-07.png)

## C. Pridėkite savo kortelę

**8 žingsnis.** Kairiajame meniu atverkite **Billing → Payment methods** ir spauskite **Add new card**.

![Step 8](images/northflank/nf-08.png)

**9 žingsnis.** Įveskite kortelės duomenis ir spauskite **Add card**. Prie **Current plan** turi būti nurodyta **Developer Sandbox**.

![Step 9](images/northflank/nf-09.png)

**10 žingsnis.** Jūsų kortelė dabar rodoma sąraše.

![Step 10](images/northflank/nf-10.png)

## D. Įdiekite Toolkit naudodami šabloną

**11 žingsnis.** Kairiajame meniu atverkite **Templates → Templates** ir spauskite **Create template**.

![Step 11](images/northflank/nf-11.png)

**12 žingsnis.** Pavadinkite jį **Toolkit**, palikite **Enable GitOps** išjungtą, pasirinkite **Project** ir spauskite **Continue**.

![Step 12](images/northflank/nf-12.png)

**13 žingsnis.** Atverkite kortelę **Code**. Ištrinkite viską, kas yra kodo laukelyje (**Ctrl+A**, tada **Delete**). Žemiau esančiame sąraše
atverkite savo regioną, spauskite **kopijavimo mygtuką** jo kodo laukelio viršuje dešinėje, įklijuokite į Northflank kodo laukelį
(**Ctrl+V**) ir spauskite **Create template**.

![Step 13](images/northflank/nf-13.png)

Pasirinkite **arčiausiai jūsų** esantį regioną:

<details>
<summary><b>JAV - centras</b> &nbsp;<code>us-central</code></summary>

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
<summary><b>JAV - rytai</b> &nbsp;<code>us-east1</code></summary>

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
<summary><b>JAV - rytai - Ohajas</b> &nbsp;<code>us-east-ohio</code></summary>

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
<summary><b>JAV - vakarai</b> &nbsp;<code>us-west</code></summary>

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
<summary><b>JAV - vakarai - Kalifornija</b> &nbsp;<code>us-west-california</code></summary>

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
<summary><b>Kanada - centras</b> &nbsp;<code>canada-central</code></summary>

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
<summary><b>Pietų Amerika - rytai</b> &nbsp;<code>southamerica-east</code></summary>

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
<summary><b>Europa - vakarai</b> &nbsp;<code>europe-west</code></summary>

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
<summary><b>Europa - vakarai - Frankfurtas</b> &nbsp;<code>europe-west-frankfurt</code></summary>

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
<summary><b>Europa - vakarai - Nyderlandai</b> &nbsp;<code>europe-west-netherlands</code></summary>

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
<summary><b>Europa - vakarai - Ciurichas</b> &nbsp;<code>europe-west-zurich</code></summary>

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
<summary><b>Afrika - pietūs</b> &nbsp;<code>africa-south</code></summary>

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
<summary><b>Azija - rytai</b> &nbsp;<code>asia-east</code></summary>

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
<summary><b>Azija - šiaurės rytai</b> &nbsp;<code>asia-northeast</code></summary>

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
<summary><b>Azija - pietūs - Delis</b> &nbsp;<code>asia-south-delhi</code></summary>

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
<summary><b>Azija - pietryčiai</b> &nbsp;<code>asia-southeast</code></summary>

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
<summary><b>Australija - pietryčiai</b> &nbsp;<code>australia-southeast</code></summary>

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

**14 žingsnis.** Šablono puslapyje spauskite **Run** (viršuje dešinėje).

![Step 14](images/northflank/nf-14.png)

**15 žingsnis.** Spauskite **Run** dar kartą, kad jį paleistumėte.

![Step 15](images/northflank/nf-15.png)

## E. Atidarykite savo Toolkit

**16 žingsnis.** Kairiajame meniu spauskite **Dashboard**. Jūsų regione rodomas projektas **Toolkit** — spustelėkite jį.

![Step 16](images/northflank/nf-16.png)

**17 žingsnis.** Skiltyje **Services** matote **toolkit**. Palaukite, kol jo būsena taps **Running** (pirmasis paleidimas trunka
minutę ar dvi), tada spustelėkite **toolkit**.

![Step 17](images/northflank/nf-17.png)

**18 žingsnis.** Atverkite **Networking**. Skiltyje **Port will be accessible at**, šalia adreso **Public** (jis baigiasi
**.code.run**), spauskite nuorodos atidarymo piktogramą. **Įsidėkite šį adresą į žymes** — tai jūsų Toolkit.

![Step 18](images/northflank/nf-18.png)

**19 žingsnis.** Atsidaro Toolkit. **Iš karto susikurkite programėlės slaptažodį** — kol to nepadarysite, jį galės nustatyti bet kas, turintis
adresą — ir spauskite **Nustatyti slaptažodį**.

![Step 19](images/northflank/nf-19.png)

**20 žingsnis.** Prisijunkite su savo Lymow paskyra — el. paštu ir slaptažodžiu arba per Google.

**21 žingsnis.** Atverkite **Nustatymai → Laiko juosta** ir patikrinkite, kad rodoma jūsų juosta. Tvarkaraščiai vykdomi pagal šią laiko juostą.

## F. Jūsų telefonas

**22 žingsnis.** Toolkit atidarykite **Nustatymai → Prieiga iš telefono ir pranešimai**, spauskite **📱 Rodyti telefono QR ir nuotolinę nuorodą** ir nuskaitykite QR kodą telefonu. Tai jūsų nuolatinė nuoroda.

**23 žingsnis.** Pridėkite ją į pradžios ekraną: **iPhone** — Bendrinti **⬆️** → **Pridėti į pradžios ekraną**; **Android** — **⋮** →
**Pridėti į pradžios ekraną**.

**24 žingsnis.** Atidarykite Toolkit **iš tos piktogramos**, eikite į **Nustatymai → Prieiga iš telefono ir pranešimai**, įjunkite
pranešimus ir spauskite **Siųsti testą**.

## Atnaujinimas

**Atnaujinimai įsidiegia patys.** Šablonas jūsų projekte taip pat sukuria darbo eigą pavadinimu **toolkit-nightly-update**:
kiekvieną naktį maždaug **3 val.** jūsų regiono laiku (vasaros laiku — 4 val.) ji iš naujo paleidžia Toolkit, kuris
tada veikia su naujausia versija, išlaikydamas jūsų nustatymus. Kol paleidžiamas iš naujo, Toolkit minutę ar dvi nepasiekiamas.

Norite naujos versijos anksčiau? Northflank → projektas **Toolkit** → **Services** → **toolkit** → **Restart**.

## Verta žinoti

- **Kamera:** WiFi kamera veikia ir namuose, ir ne namuose *(v2.15.0)*, per pačios vejapjovės WiFi — tiesiogiai per jūsų namų
  tinklą, kai esate namuose, kitu atveju internetu arba per Lymow debesies tarpinį serverį. Kameros eilutėje nurodoma, kaip:
  **tiesiogiai**, **internetu** arba **per debesį**. 4G naudoja vejapjovės mobiliojo ryšio duomenis.
- **Bluetooth** funkcijos nepasiekiamos.
- Vienai Lymow paskyrai naudokite **vieną** Toolkit. Nepalikite namuose veikiančio Toolkit su ta pačia paskyra.

## Jei kas nors nepavyksta

- **Po paleidimo iš naujo vėl prašoma sukurti programėlės slaptažodį:** trūksta saugyklos. Atverkite **Templates**, atverkite savo
  šabloną ir dar kartą spauskite **Run** (14–15 žingsniai) — tai sutaiso diegimą ir išsaugo visus ten esančius duomenis.
- **Paslauga nuolat pati paleidžiama iš naujo:** atverkite jos **Logs** ir atsiųskite juos kartu su [klaidos pranešimu](Reporting-Bugs-and-Security-lt).
- Visa kita: [Trikčių šalinimas](Troubleshooting-lt) ir [DUK](FAQ-lt).
