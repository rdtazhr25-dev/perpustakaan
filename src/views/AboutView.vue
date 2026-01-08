<template>
  <!-- Default -->
  <div>
    <h1 class="box block wood">This is an about page</h1>
    <p class="box block wood">Ini juga block</p>
    <span class="box inline-block orange">ini inline</span>
    <span class="box inline-block orange">ini inline juga</span>
    <a href="#" class="box inline-block orange">Ini Link</a>
    <span class="box inline-block orange">ini inline juga</span>
    <div class="box">Block</div>
    <div class="box gap">
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
    </div>

    <div class="box red absolute top">Absolute membuate element melayang diatas</div>
  </div>

  <hr style="margin: 2rem 0" />

  <!-- flex -->
  <div>
    <div class="box flex wood">Ini Flex</div>
    <div class="box flex wood column gap">
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
    </div>
    <div class="box inline-flex orange">Ini Inline Flex</div>
    <div class="box inline-flex column gap orange">
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
      <div class="">Anak -</div>
    </div>
  </div>
</template>

<style>
.block {
  /* display: block; */
}

.inline-block {
  /* display: inline-block; */
}

.box {
  padding: 10px;
  margin: 10px 5px;
}

.orange {
  background-color: orange;
}

.wood {
  background-color: rgb(135, 181, 222);
}

.blue {
  background-color: blue;
}

.gray {
  background-color: gray;
}

.red {
  background-color: red;
}

.flex {
  display: flex;
}

.inline-flex {
  display: inline-flex;
}

.gap {
  gap: 10px;
}

.row {
  flex-direction: row;
}

.column {
  flex-direction: column;
}

.absolute {
  position: absolute;
}

.relative {
  position: relative;
}

.top {
  bottom: 100px;
}
</style>
