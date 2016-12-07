If the Field Papers server has crashed, here are the basic steps to reboot everything:

```
ssh -i ~/.ssh/fieldpapers.us-east-1.pem core@tasks.fieldpapers.org
docker kill fp-tasks # will automatically restart
```

Note, you need the `fieldpapers.us-east-1.pem` key to log in to the server. Ask @mojodna or @almccon to get this key.