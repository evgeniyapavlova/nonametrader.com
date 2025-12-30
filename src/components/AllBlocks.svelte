<script>
	import { base } from '$app/paths';
	import Photo from './Photo.svelte';
	import Photo2 from './Photo2.svelte';
	import Line from './Line.svelte';
</script>

<section class="title">
	<h1>นิรนาม เทรดเดอร์</h1>
	<h2>
		ที่นี่ เทรดเดอร์ไม่ได้แค่เทรด — แต่ยกระดับวิธีคิดกลยุทธ์และผลลัพธ์ทางการเงินของคุณ <br />
		ประสบการณ์การสนับสนุนและการท่องเที่ยวทุกอย่างรวมไว้ที่เดียว
	</h2>
	<h3>
		ลิงค์สำหรับหน้าโปรไฟล์ของนิรนามเทรดเดอร์ <br />
		ขอเข้ากลุ่ม "เรียนรู้การเทรดกับนิรนามเทรดเดอร์"
	</h3>

	<div class="trader-photo">
		<Photo2 />
	</div>

	<div class="cta">
		<a href="https://lin.ee/W8J7Igt">
			<Line />
			<span>ยินดีต้อนรับสู่หนึ่งในคอมมูนิตี้ของเทรดเดอร์ที่ใหญ่ที่สุด</span>
		</a>
	</div>
</section>

<section class="content">
	<div class="content-photo">
		<Photo />
	</div>
</section>
