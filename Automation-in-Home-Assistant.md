This is a minimal automation in Home Assistant (YAML style) that will write a message to the logs at the `warning` level. It includes the trigger data, allowing you to observe what data arrives at Home Assistant after executing the trigger.

```yaml
automation old:
  trigger:
    platform: webhook
    webhook_id: secretwebhookid
  action:
    service: system_log.write
    data_template:
      message: "{{ trigger.json }}"
      level: warning
```

If you add a trigger with the trigger data `{"test": "foo"}` and check the _Include user_ checkbox, the output will look something like this:

```
2020-01-17 22:22:37 WARNING (MainThread) [homeassistant.components.system_log.external] {'test': 'foo', 'user': 'john.doe'}
```