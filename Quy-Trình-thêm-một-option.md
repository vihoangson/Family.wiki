# Quy Trình thêm một option
## Thêm đoạn này để điều khiển

`	<hr>`

	`<h2>Size video</h2>`
	`<div class="input-group">`
		`<input type="text" class="form-control option-value" name="size-video" aria-label="...">`
		`<div class="input-group-btn">`
			`<button class="btn btn-default save-button">Save</button>`
		`</div>`
	`</div>`


## Sử dụng 
**Trong view**
> <?= $options["size-video"]->option_content  ?>

**Trong controller**
> $this->options