# 🧰 Ansible Infrastructure Automation Project

Dieses Repository enthält eine **professionelle, rollenbasierte Ansible-Struktur**, 
um Server automatisiert zu konfigurieren. Die Struktur ist geeignet für kleine bis mittelgroße IT-Infrastrukturen, DevOps-Teams und Lernzwecke.

---

## 📁 Projektstruktur

```bash
ansible-project/
├── ansible.cfg
├── inventory/
│   ├── dev/
│   │   ├── hosts.yml
│   │   ├── group_vars/
│   │   │   └── all.yml
│   │   └── host_vars/
│   │       └── web1.yml
│   └── prod/
│       └── ...
├── playbooks/
│   ├── site.yml
│   ├── webserver.yml
│   └── db.yml
├── roles/
│   ├── nginx/
│   │   ├── tasks/
│   │   ├── handlers/
│   │   ├── templates/
│   │   ├── defaults/
│   │   ├── vars/
│   │   └── meta/
│   └── mysql/
├── collections/
│   └── requirements.yml
└── README.md
