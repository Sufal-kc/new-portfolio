<script lang="ts">
    //defining nabar component with links
    const links = [
        {name: 'About', path:'/about'},
        {name: 'Projects', path:'/projects'},
        {name: 'Writing', path:'/writing'}
    ];

</script>

<header class="navbar">
  <nav class="nav-container">
    <a href="/" class="logo">Your Name</a>

    <ul>
      {#each links as link}
        <li>
          <a href={link.path}>{link.name}</a>
        </li>
      {/each}
    </ul>
  </nav>
</header>

<style lang="css">
  .navbar {
    background-color: #333; /* Dark background for visibility */
    color: white;
    padding: 1rem 0;
  }
  .nav-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 1.5rem;
  }
  .logo {
    font-size: 1.5rem;
    font-weight: bold;
    color: white;
    text-decoration: none;
  }
  ul {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    gap: 20px;
  }
  a {
    color: white;
    text-decoration: none;
    padding: 0.5rem;
    transition: color 0.2s;
  }
  a:hover {
    color: #8aa9f8; /* A light blue hover effect */
  }