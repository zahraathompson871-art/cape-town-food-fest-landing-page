<template>
    <div class="ticket-card" :class="{'featured' : ticket.isFeatured}">

        <div v-if="ticket.isFeatured" class="featured-badge">
           ⭐ Featured
        </div>

        <h2 class="ticket-name">{{ ticket.name }}</h2>

        

        <p class="ticket-description">{{ ticket.description }}</p>

        <ul class="benefits-list">
            <li v-for="item in ticket.benefits" :key="item">{{ item }}</li>
        </ul>
        
        <div class="price">R{{ ticket.price }}</div>

        <button
        class="favourite-btn"
        @click="handleFavouriteClick"
        :class="{'active': ticket.isFavourite}">
    {{ ticket.isFavourite ? '🤍':'💖' }} Favourite</button>
    </div>
</template>

<script>
export default{
    name: 'Ticketcard',
    props:{
        ticket:{
          type: Object,
          required: true
        }
    }, 
    methods:{
        handleFavouriteClick(){
            this.$emit('toggle-favourite', this.ticket.id);
        }
    }
}
</script>

<style scoped>
    .ticket-card{
        border: 1px solid #e0e0e0;
        border-radius: 12px;
        padding: 1.5rem;
        margin: 1rem;
        background: #b4d367;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        transition: transform 0.2s, box-shadow 0.2s;
        color: white;
        height: 100%;
        font-family: 'Courier New', Courier, monospace;
    }

    .ticket-card:hover {
        transform: translateY(-4px);
        box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1)
    }

    .featured {
        border-color: #19350c;
        border-width: 2px;
        background: white;
        color: black;

    }

    .featured-badge{
        background: #f2762e;
        color: white;
        padding: 0.4rem 1rem;
        border-radius: 20px;
        display: inline-block;
        margin-bottom: 1rem;
        font-weight: bold;
        font-size: 0.9rem;
    }

    .ticket-name{
        color: #406768;
        margin-bottom: 0.5rem;
        font-size: 2rem;
        text-align: center;
    }

    .price{
        font-size: 1.5rem;
        font-weight: bold;
        color: #687d31;
        margin: 1rem 0;
        text-align: center;
    }

    .benefits-list{
        list-style: none;
        padding: 0;
        margin: 1.5rem 0;
        text-align: left;
    }

    .benefits-list li{
        padding: 0.5rem 0;
        border-bottom: 1px dashed #eee;
    }

    .benefits-list li:last-child{
        border-bottom: none;
    }

    .favourite-btn{
        background: #ff6b6b;
        color: white;
        border: none;
        padding: 0.8rem 1.5rem;
        border-radius: 8px;
        cursor: pointer;
        font-size: 1rem;
        transition: background 0.2s;
        margin-top: 1rem;
        font-family: 'Courier New', Courier, monospace;
        
    }

    .favourite-btn:hover {
        background: #ff5252;
    }

    .favourite-btn.active{
        background: #ff4757;
    }
</style>