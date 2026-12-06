🌐 [🇬🇧 English](Install-Northflank) · [🇳🇱 Nederlands](Install-Northflank-nl) · [🇩🇪 Deutsch](Install-Northflank-de) · [🇫🇷 Français](Install-Northflank-fr) · [🇪🇸 Español](Install-Northflank-es) · [🇩🇰 Dansk](Install-Northflank-da) · [🇫🇮 Suomi](Install-Northflank-fi) · [🇸🇪 Svenska](Install-Northflank-sv) · [🇨🇿 Čeština](Install-Northflank-cs) · [🇸🇰 Slovenčina](Install-Northflank-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Install-Northflank-et) · [🇱🇻 Latviešu](Install-Northflank-lv) · [🇱🇹 Lietuvių](Install-Northflank-lt) · [🇮🇹 Italiano](Install-Northflank-it) · [🇵🇹 Português](Install-Northflank-pt) · [🇨🇳 简体中文](Install-Northflank-zh) · [🇵🇱 Polski](Install-Northflank-pl) · [🇭🇷 Hrvatski](Install-Northflank-hr) · [🇸🇮 Slovenščina](Install-Northflank-sl) · [🇳🇴 Norsk bokmål](Install-Northflank-nb) · [🇲🇾 Bahasa Melayu](Install-Northflank-ms) · [🇮🇳 தமிழ்](Install-Northflank-ta)

# A Toolkit futtatása online (Northflank)

Nincs folyamatosan bekapcsolt számítógépe? A Toolkit futhat a **Northflank** online tárhelyszolgáltatáson, annak ingyenes
**Developer Sandbox** csomagjában. Bármely böngészőből és a telefonjáról is megnyithatja, otthon és távol egyaránt.

**Szükséges:** a Lymow-fiókja, egy hitel- vagy betéti kártya (a Northflank csak a fiók ellenőrzésére használja) és körülbelül
15 perc. Végezze el a lépéseket sorban — minden kép az adott lépés képernyőjét mutatja.

## A. Northflank-fiók létrehozása

**1. lépés.** Nyissa meg a **[northflank.com](https://northflank.com)** oldalt, és nyomja meg a **Sign up** gombot. Válassza a **Google**, a **GitHub** vagy a
**Sign up with email** lehetőséget.

![Step 1](images/northflank/nf-01.png)

**2. lépés.** Adjon meg egy felhasználónevet (**Username**), pipálja be az **I agree to the Terms of Service and the Privacy Policy** jelölőnégyzetet, és nyomja meg a
**Continue** gombot.

![Step 2](images/northflank/nf-02.png)

**3. lépés.** A **Choose a plan** alatt kattintson a **Developer Sandbox** (ingyenes platformcsomag) lehetőségre.

![Step 3](images/northflank/nf-03.png)

**4. lépés.** Ellenőrizze, hogy a **Developer Sandbox** van kékkel bekeretezve — nem a **Pay as you go** —, és nyomja meg a **Continue** gombot.

![Step 4](images/northflank/nf-04.png)

## B. Az üres kezdőprojekt eltávolítása

A Northflank létrehoz egy **Default** nevű üres projektet, és kéri, hogy telepítsen bele valamit. Ne telepítsen oda semmit:
az ingyenes csomag csak egy projektet enged, és a D. részben lévő sablon létrehozza a Toolkit sajátját.

**5. lépés.** A **Welcome to your new project** képernyőn nyomja meg a **⋯** gombot (jobb felül), és válassza a **Delete project** lehetőséget.

![Step 5](images/northflank/nf-05.png)

**6. lépés.** Nyomja meg a **Delete project** gombot.

![Step 6](images/northflank/nf-06.png)

**7. lépés.** Írja be: **Default**, majd nyomja meg a **Delete** gombot.

![Step 7](images/northflank/nf-07.png)

## C. A kártya hozzáadása

**8. lépés.** A bal oldali menüben nyissa meg a **Billing → Payment methods** menüpontot, és nyomja meg az **Add new card** gombot.

![Step 8](images/northflank/nf-08.png)

**9. lépés.** Töltse ki a kártyaadatokat, és nyomja meg az **Add card** gombot. A **Current plan** mezőben **Developer Sandbox** kell, hogy szerepeljen.

![Step 9](images/northflank/nf-09.png)

**10. lépés.** A kártyája most már szerepel a listában.

![Step 10](images/northflank/nf-10.png)

## D. A Toolkit telepítése a sablonnal

**11. lépés.** A bal oldali menüben nyissa meg a **Templates → Templates** menüpontot, és nyomja meg a **Create template** gombot.

![Step 11](images/northflank/nf-11.png)

**12. lépés.** Nevezze el **Toolkit**-nek, hagyja kikapcsolva az **Enable GitOps** kapcsolót, válassza a **Project** lehetőséget, és nyomja meg a **Continue** gombot.

![Step 12](images/northflank/nf-12.png)

**13. lépés.** Nyissa meg a **Code** lapot. Töröljön mindent a kódmezőből (**Ctrl+A**, majd **Delete**). Nyissa le a régióját
az alábbi listában, nyomja meg a kódmezője jobb felső sarkában lévő **másolás gombot**, illessze be a Northflank kódmezőjébe
(**Ctrl+V**), és nyomja meg a **Create template** gombot.

![Step 13](images/northflank/nf-13.png)

Válassza az **Önhöz legközelebbi** régiót:

<details>
<summary><b>USA - Közép</b> &nbsp;<code>us-central</code></summary>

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
<summary><b>USA - Kelet</b> &nbsp;<code>us-east1</code></summary>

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
<summary><b>USA - Kelet - Ohio</b> &nbsp;<code>us-east-ohio</code></summary>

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
<summary><b>USA - Nyugat</b> &nbsp;<code>us-west</code></summary>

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
<summary><b>USA - Nyugat - Kalifornia</b> &nbsp;<code>us-west-california</code></summary>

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
<summary><b>Kanada - Közép</b> &nbsp;<code>canada-central</code></summary>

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
<summary><b>Dél-Amerika - Kelet</b> &nbsp;<code>southamerica-east</code></summary>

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
<summary><b>Európa - Nyugat</b> &nbsp;<code>europe-west</code></summary>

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
<summary><b>Európa - Nyugat - Frankfurt</b> &nbsp;<code>europe-west-frankfurt</code></summary>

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
<summary><b>Európa - Nyugat - Hollandia</b> &nbsp;<code>europe-west-netherlands</code></summary>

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
<summary><b>Európa - Nyugat - Zürich</b> &nbsp;<code>europe-west-zurich</code></summary>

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
<summary><b>Afrika - Dél</b> &nbsp;<code>africa-south</code></summary>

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
<summary><b>Ázsia - Kelet</b> &nbsp;<code>asia-east</code></summary>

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
<summary><b>Ázsia - Északkelet</b> &nbsp;<code>asia-northeast</code></summary>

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
<summary><b>Ázsia - Dél - Delhi</b> &nbsp;<code>asia-south-delhi</code></summary>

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
<summary><b>Ázsia - Délkelet</b> &nbsp;<code>asia-southeast</code></summary>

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
<summary><b>Ausztrália - Délkelet</b> &nbsp;<code>australia-southeast</code></summary>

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

**14. lépés.** A sablon oldalán nyomja meg a **Run** gombot (jobb felül).

![Step 14](images/northflank/nf-14.png)

**15. lépés.** Az indításhoz nyomja meg újra a **Run** gombot.

![Step 15](images/northflank/nf-15.png)

## E. A Toolkit megnyitása

**16. lépés.** A bal oldali menüben nyomja meg a **Dashboard** gombot. A **Toolkit** projekt a régiójában szerepel — kattintson rá.

![Step 16](images/northflank/nf-16.png)

**17. lépés.** A **Services** alatt látható a **toolkit**. Várja meg, amíg az állapota **Running** lesz (az első indítás egy-két
percet vesz igénybe), majd kattintson a **toolkit** elemre.

![Step 17](images/northflank/nf-17.png)

**18. lépés.** Nyissa meg a **Networking** lapot. A **Port will be accessible at** alatt, a **Public** cím mellett (a vége
**.code.run**) nyomja meg a hivatkozásmegnyitó ikont. **Mentse el ezt a címet a könyvjelzői közé** — ez az Ön Toolkitje.

![Step 18](images/northflank/nf-18.png)

**19. lépés.** Megnyílik a Toolkit. **Azonnal hozza létre az alkalmazásjelszavát** — amíg ezt nem teszi meg, bárki beállíthatná, aki ismeri a címet
—, majd nyomja meg a **Jelszó beállítása** gombot.

![Step 19](images/northflank/nf-19.png)

**20. lépés.** Jelentkezzen be a Lymow-fiókjával — e-mail-címmel és jelszóval, vagy Google-fiókkal.

**21. lépés.** Nyissa meg a **Beállítások → Időzóna** szakaszt, és ellenőrizze, hogy az Ön időzónáját mutatja. Az ütemezések ezen időzóna szerint futnak.

## F. A telefonja

**22. lépés.** A Toolkitben nyissa meg a **Beállítások → Telefonos elérés és értesítések** részt, nyomja meg a **📱 Telefonos QR és távoli hivatkozás megjelenítése** gombot, és olvassa be a QR-kódot a telefonjával. Ez az Ön állandó hivatkozása.

**23. lépés.** Adja hozzá a kezdőképernyőhöz: **iPhone** — Megosztás **⬆️** → **Hozzáadás a kezdőképernyőhöz**; **Android** — **⋮** →
**Hozzáadás a kezdőképernyőhöz**.

**24. lépés.** Nyissa meg a Toolkitet **erről az ikonról**, lépjen a **Beállítások → Telefonos elérés és értesítések** szakaszra, kapcsolja be
az értesítéseket, és nyomja meg a **Teszt küldése** gombot.

## Frissítés

**A frissítések maguktól települnek.** A sablon egy **toolkit-nightly-update** nevű munkafolyamatot is beállít a
projektjében: minden éjjel körülbelül **hajnali 3-kor** a régiója ideje szerint (nyári időszámításkor 4-kor) újraindítja a Toolkitet, amely
ezután a legújabb verziót futtatja, a beállításai megtartásával. A Toolkit az újraindítás alatt egy-két percig nem érhető el.

Hamarabb szeretne új verziót? Northflank → **Toolkit** projekt → **Services** → **toolkit** → **Restart**.

## Jó tudni

- **Kamera:** a WiFi-kamera otthon és otthonától távol is működik *(v2.15.0)*, a fűnyíró saját WiFi-kapcsolatán keresztül —
  otthon közvetlenül az otthoni hálózaton át, egyébként az interneten vagy a Lymow felhős közvetítőjén keresztül. A kamera
  sora jelzi, melyik: **közvetlen**, **internet** vagy **felhőn keresztül**. A 4G a fűnyíró mobiladatát használja.
- A **Bluetooth**-funkciók nem érhetők el.
- Lymow-fiókonként **egy** Toolkitet futtasson. Ne hagyjon otthon is futni egy Toolkitet ugyanazon a fiókon.

## Ha valami nem működik

- **Újraindítás után ismét alkalmazásjelszó létrehozását kéri:** hiányzik a tároló. Nyissa meg a **Templates** menüpontot, nyissa meg a
  sablonját, és nyomja meg újra a **Run** gombot (14–15. lépés) — ez helyreállítja a telepítést, és megtartja az ott lévő adatokat.
- **A szolgáltatás magától folyton újraindul:** nyissa meg a **Logs** lapját, és küldje el a naplókat egy [hibajelentéssel](Reporting-Bugs-and-Security-hu).
- Minden más: [Hibaelhárítás](Troubleshooting-hu) és [GYIK](FAQ-hu).
