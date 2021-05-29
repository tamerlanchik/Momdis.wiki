Welcome to the Momdis wiki!

## Полезные команды
* конвертировать файлы с русской кодировкой из Win в Unix

`
for file in $(find ./ | grep '.m$'); do iconv -c -f WINDOWS-1251 -t UTF-8 $file > ../unix/$file; done
`
* удалить `.asv` файлы

`
find . -name "*.asv" -delete
`