# Install java
## Apt based distros
Run in terminal `sudo apt-get update` then `sudo apt-get install openjdk-8-jre `
## CentOS and Fedora
Run in terminal `sudo yum install java-1.8.0-openjdk`
## Download lavalink.jar
Run in terminal `wget https://ci.fredboat.com/repository/download/Lavalink_Build/2252:id/Lavalink.jar`

# Editing state.py in the local Discord install
Run in terminal `python3.6 -m site` after running that you should see multiple file locations listed, find the one that looks like `/usr/local/lib/python3.6/dist-packages` or `/usr/local/lib/python3.6/site-packages` then run in terminal `sudo nano state.py` Goto line 791 and make it look like this 
```
def parse_voice_server_update(self, data):
        self.dispatch('voice_server_update', data)
        
        try:
            key_id = int(data['guild_id'])
        except KeyError:
            key_id = int(data['channel_id'])

        vc = self._get_voice_client(key_id)
        if vc is not None:
            compat.create_task(vc._create_socket(key_id, data))
```
