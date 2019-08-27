## Generate and Publish Key pairs

```bash
gpg --full-gen-key
gpg --send-key [KEY_ID]
```
## Applying following changes to maven's settings.xml

### JIRA Credentials
```xml
<settings>
<servers>
<server>
<id>ossrh</id>
<username>your-jira-id</username>
<password>your-jira-pwd</password>
</server>
</servers>
</settings>```

### GPG Passphrase

```xml
<settings>
<profiles>
<profile>
<id>ossrh</id>
<activation>
<activeByDefault>true</activeByDefault>
</activation>
<properties>
<gpg.passphrase>[your_gpg_passphrase]</gpg.passphrase>
</properties>
</profile>
</profiles>
</settings>
```

## Uploading artifacts

Run following command from twister2 source root

```
./util/mvn/deploy-to-maven-central.sh {gpg_key_name} {twister2_version}
```
