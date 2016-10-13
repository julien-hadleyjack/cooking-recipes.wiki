1. Install [asciidoctor-epub3](https://github.com/asciidoctor/asciidoctor-epub3)
2. `cd documentation`
2. `ruby ./create-ebook-files.rb | asciidoctor-epub3 -a site-baseurl=".." -a skip-front-matter -o test.epub -`