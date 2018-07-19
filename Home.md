Welcome to the jsonFilter wiki!

cat json.awk
BEGIN { FS="[" ; print "###"}
{print $2}
END {print "##"}

commmand to be run:
awk -f json.awk tmp.json | grep trackingId >>tmp1.json


cat jsonval.sh
#!/bin/bash
function jsonval {
    temp= cat tmp1.json | sed 's/\\\\\//\//g' | sed 's/[{}]//g' | awk -v k="text" '{n=split($0,a,","); for (i=1; i<=n; i++) print a[i]}' | sed 's/\"\:\"/\|/g' | sed 's/[\,]/ /g' | sed 's/\"//g' | cut -d":" -f2| sed -e 's/^ *//g' -e 's/ *$//g'
    echo ${temp##*|}
}

sh jsonval.sh >> out.txt
list=$(cat out.txt | sed 's/[^0-9]*//g')

while read -r line; do     echo "... $line ..."done <<< "$list"




while read -r line; do

curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://localhost:8080/test1?id=$line

done <<< "$list"


https://docs.delphix.com/docs/reference/web-service-api-guide/so-you-want-to-work-with-delphix-apis/json-parsing

awk -F '[][]' '{print $1}' tmp1.json |awk '{gsub("}," , "\n")} 1' | sed -e s'/{//g' -e 's/}//g' | awk -F "," '{print $1,$3,$4,$6}'

