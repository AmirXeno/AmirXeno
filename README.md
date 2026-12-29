# Amir Masoud Ashoori

I work on Linux infrastructure, automation and service reliability. I use recovery drills to find out which data survives an outage and what an operator needs to bring a service back.

[Services and projects](https://amirxeno.github.io/) · [فارسی](https://amirxeno.github.io/fa.html) · [LinkedIn](https://www.linkedin.com/in/amirmasoudashoori/)

## A restore test with one missing order

I backed up 50,000 synthetic orders, inserted one more and took the source offline. All 130 file hashes and all rows at the backup point matched after recovery. The later order was absent. The distinction matters when agreeing on acceptable data loss with a service owner.

[Read the two-page report in Persian](https://amirxeno.github.io/restore.pdf) · [English summary and limitations](https://amirxeno.github.io/#report)

## Selected repositories

- [PostgreSQL high availability](https://github.com/AmirXeno/Ansible-playbook-Patroni) — Follow a write connection through HAProxy to a Patroni leader in a three-node Ansible lab.
- [QuestHUD](https://github.com/AmirXeno/QuestHUD) — Plan work and track time on Windows with an offline-first desktop widget.
- [XenFlow](https://github.com/AmirXeno/XenFlow) — Monitor Windows hardware from a compact desktop display based on NotchFlow.
