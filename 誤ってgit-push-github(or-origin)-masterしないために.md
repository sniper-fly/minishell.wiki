https://thinca.hatenablog.com/entry/20150306/1425639218

.git/hooks/pre-pushというファイルを作成し
```bash
#!/bin/bash

while read local_ref local_sha1 remote_ref remote_sha1
do
  if [[ "${remote_ref##refs/heads/}" = "master" ]]; then
    echo "Do not push to master branch!!!"
    exit 1
  fi
done
```
以上のスクリプトを張り付け、chmod 755 pre-pushすれば  
間違ってmasterにpushしそうなときに警告して止めてくれる。