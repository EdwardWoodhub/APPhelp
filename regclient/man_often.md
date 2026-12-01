
# 查看镜像的分层大小和总大小

```
regctl image manifest ghcr.io/edwardwoodhub/my-opensuse-cli-vm:latest --format '{{range $i, $l := .GetLayers}}{{$i}} {{$l.Size}} {{$l.Digest}} {{end}}' | awk '{for(i=1;i<=NF;i+=3){sum+=$(i+1);printf "Layer %02d: %.2f MB  (%s)\n",$i,$(i+1)/1048576.0,$(i+2)}}END{printf "Total: %.2f MB\n",sum/1048576.0}'
```

如果有架构之分，请使用
```
regctl image manifest ghcr.io/edwardwoodhub/my-opensuse-cli-vm:latest --platform linux/amd64 --format '{{range $i, $l := .GetLayers}}{{$i}} {{$l.Size}} {{$l.Digest}} {{end}}' | awk '{for(i=1;i<=NF;i+=3){sum+=$(i+1);printf "Layer %02d: %.2f MB  (%s)\n",$i,$(i+1)/1048576.0,$(i+2)}}END{printf "Total: %.2f MB\n",sum/1048576.0}'
```
