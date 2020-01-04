Tu peux probablement effacer un appel avec VoiceService.VoiceApplication:clearCallList

info pour explorer:

curl -s http://livebox.home/sdkut/semantic/sah/Content/CallLog/deleteEntry.js  | js-beautify
curl -s http://livebox.home/sdkut/apis/pcb/VoiceService/clearCallList.json | jq

