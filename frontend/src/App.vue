<template>
  <!-- <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/about">About</router-link>
  </nav> -->

  <Messages/>
  <router-view/>
</template>

<style>
 #app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  /* text-align: center; */
  color: #2c3e50;
}

/*nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
} */

 ul {
  margin-block-start: 0;
  margin-block-end: 0;
  padding-inline-start: 1em;
  max-width: 100%;
  width: 100%;
 }
 
 li {
  list-style: none;
  padding: 0.75em;
  margin: 0 1em;
  display: inline-block;
  width: 70%;
  max-width: 70%;
 }

 .zoom-text {
   display: inline-block; 
   transition: transform 0.3s ease-in-out;
 }

 .zoom-text:hover {
   /* transform: scale(1.1); */
   cursor: pointer;
   background-color: #e3e1e1;
 }
</style>
