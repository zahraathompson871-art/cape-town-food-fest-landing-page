<template>
  <div id="app">
    <header>
      <h1>Cape Town Food Fest</h1>
      <p class="subtitle">An annual outdoor food festival celebrating chefs, street vendors, and musicians</p>
    </header>

    <main>
      <div class="ticket-container">
        <Ticketcard
          v-for="ticket in tickets"
          :key="ticket.id"
          :ticket="ticket"
          @toggle-favourite="toggleFavourite"
          />
      </div>
    </main>

    <footer>
      <p>Cape Town Food Fest 2025 | Celebrating The Beauty Of Food Since 1998  </p>
    </footer>
  </div>
</template>

<script>
  import Ticketcard from './components/TicketCard.vue'
  export default {
    name: 'App', 
    components:{Ticketcard},
    data() {
      return{
        tickets:[
          {
            id: 1,
            name: "Bronze",
            price: 250,
            description: "Essential Festival Experience",
            benefits: ["General Admission", "2 Food Sample tokens", "Event Program"],
            isFeatured: false,
            isFavourite: false
          },

          {
            id: 2,
            name: "Silver",
            price: 450,
            description: "Enhanced Food Journey",
            benefits: ["General Admission", "5 Food Sample tokens", "1 Drink Voucher", "Festival Tote Bag"],
            isFeatured: true,
            isFavourite: false
          },

          {
            id: 3,
            name: "Gold",
            price: 750,
            description: "Ultimate VIP Experience",
            benefits: ["VIP Fast Entry", "Unlimited Food Samples", "3 Premium Drink Vouchers", "Chef Meet & Greet", "VIP Lounge Access"],
            isFeatured: false,
            isFavourite: false
          },
        ]
      }
    },
    methods: {
      toggleFavourite(ticketId){
        const ticket = this.tickets.find(t => t.id === ticketId);
        if (ticket){
          ticket.isFavourite = !ticket.isFavourite;
        }
      }
    }
  }
</script>


<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  
}

body {
  font-family: sans-serif;
}

main {
  padding: 1rem;
}

.ticket-container{
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
  padding: 2rem;
}

h1{
  color: #687d31;
  font-size: 5rem;
  text-align: center;
  font-family: 'Courier New', Courier, monospace;
}

p{
  color: #406768;
  font-size: 1.5rem;
  text-align: center;
  padding: 2px;
}

footer{
  font-family: 'Courier New', Courier, monospace;
  font-size: 0.5px;
  
}
</style>