# Marp CLI を Docker で実行する（Node.js 不要）
MARP := docker run --rm --init -v "$(CURDIR)":/home/marp/app -e LANG=ja_JP.UTF-8 marpteam/marp-cli:v4.1.2

.PHONY: html pdf pptx watch clean

html: ## slides.html を生成
	$(MARP) slides.md -o dist/slides.html

pdf: ## slides.pdf を生成
	$(MARP) slides.md --pdf --allow-local-files -o dist/slides.pdf

pptx: ## slides.pptx を生成
	$(MARP) slides.md --pptx --allow-local-files -o dist/slides.pptx

watch: ## http://localhost:8081 でプレビュー（保存すると自動リロード）
	docker run --rm --init -it -v "$(CURDIR)":/home/marp/app -p 127.0.0.1:8081:8080 -p 127.0.0.1:37717:37717 \
		-e LANG=ja_JP.UTF-8 marpteam/marp-cli:v4.1.2 -s .

clean:
	rm -rf dist
