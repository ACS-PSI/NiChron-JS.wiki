# How Use
## For first create a **P** DOM Element in your HTML
`<p id="TimeAgo"></p>`
## Then set `data-timeAgo` in `<p>`
`<p id="TimeAgo" data-timeAgo="July 14, 2019 16:45:15"></p>`
## And in your script set:
`    var TimeAgo1 = new TimeAgo({
      selector: {
                pId: 'TimeAgo1', // Id of the element
            },
            update: {
                active: true, // if true Interval is enabled else is disabled
                interval: '1000' // cannot be less than 1000 (miliseconds)
            }
    });`