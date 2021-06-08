  const sections = [
{
    classes: {
      containerClasses: 'max-w-screen-xl mx-auto relative',
      olClasses: 'grid grid-cols-1 sm:grid-cols-12 gap-10',
      imageClasses: 'h-52'
    },
    widget: {
      name: 'Posts',
      component: 'HorizontalVariant',
      title: 'LIFESTYLE',
      slug: 'lifestyle',
      type: 'categories',
      type_id: 278,
      orderBy: 'id',
      order: 'desc',
      count: 6
    }
  },
  {
    classes: {
      containerClasses: 'max-w-screen-lg mx-auto relative my-10',
      imageClasses: 'h-32'
    },
    widget: {
      name: 'Ads',
      component: 'HorizontalAds',
      image: {
        href: 'https://componentity.com',
        src: 'https://www.etilaatroz.com/wp-content/uploads/2020/11/F45-fitness-training-afghanistan.jpg'
      }
    }
  },
    {
      classes: {
        containerClasses: 'max-w-screen-lg mx-auto relative',
        olClasses: 'grid grid-cols-3 gap-2 place-content-stretch',
        sectionTitleClasses: 'max-w-screen-lg mx-auto'
      },
      widget: {
        name: 'ListWidget',
        type: 'categories',
        title: 'Categories List',
        desc: 'Most Popular Categories in order',
        count: 8,
        paginationStyle: 'loadmore',
        orderBy: 'count',
        order: 'desc',
        component: 'ListHorizontal'
      }
    },
    {
      classes: {
        containerClasses: 'max-w-screen-lg mx-auto relative',
        olClasses: 'grid grid-cols-3 gap-2 place-content-stretch',
        sectionTitleClasses: 'max-w-screen-lg mx-auto'
      },
      widget: {
        name: 'ListWidget',
        type: 'tags',
        title: 'Tags List',
        desc: 'Most Popular Tags in order',
        count: 8,
        paginationStyle: 'loadmore',
        orderBy: 'count',
        order: 'desc',
        component: 'ListHorizontal'
      }
    },
    {
      classes: {
        containerClasses: 'max-w-screen-lg mx-auto relative',
        olClasses: 'grid grid-cols-3 gap-2 place-content-stretch',
        sectionTitleClasses: 'max-w-screen-lg mx-auto'
      },
      widget: {
        name: 'ListWidget',
        type: 'users',
        title: 'Authors List',
        desc: 'Most Popular Authors in order',
        count: 8,
        paginationStyle: 'loadmore',
        orderBy: 'id',
        order: 'desc',
        component: 'ListHorizontal'
      }
    }
  ]