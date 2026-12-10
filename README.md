[youtube.html](https://github.com/user-attachments/files/36136120/youtube.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="referrer" content="strict-origin-when-cross-origin">
<title>Video search</title>
<style>
:root{color-scheme:light;--bg:#eef0f3;--text:#17191f;--box:#fff;--line:#c3c8d1;--dim:#555b68}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#15171c;--text:#eef0f3;--box:#23262e;--line:#454a56;--dim:#aab0bd}}
body{margin:0;padding:16px;background:var(--bg);color:var(--text);font-family:Verdana,sans-serif}
main{max-width:1100px;margin:auto}
form,nav,.filters{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
input,select,button{font:inherit;font-size:16px;padding:10px;border-radius:6px;border:1px solid var(--line);background:var(--box);color:var(--text)}
input{flex:1;min-width:160px}
button{cursor:pointer}
.go{background:#c4161c;color:#fff;border:0}
#grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:18px}
.card{text-align:left;padding:0;background:none;border:0;min-width:0;overflow-wrap:anywhere}
.card img{width:100%;aspect-ratio:16/9;object-fit:cover;border-radius:8px}
.card b,.card span{display:block;margin-top:4px}
.card span{font-size:13px;color:var(--dim)}
iframe{width:100%;aspect-ratio:16/9;min-height:200px;border:0}
#about{white-space:pre-wrap;overflow-wrap:anywhere;max-height:150px;overflow:auto}
a{color:inherit}
footer{margin-top:32px;font-size:13px}
</style>
</head>
<body>
<main>
<h1>Video search</h1>
<form id="keyForm"><input id="key" type="password" aria-label="API key" placeholder="YouTube Data API key"><button>Save key</button></form>
<form id="search"><input id="q" type="search" list="hints" aria-label="Search" placeholder="Search videos, channels, playlists"><datalist id="hints"></datalist><button class="go">Search</button></form>
<div class="filters">
<select id="type" aria-label="Type"><option value="video,channel,playlist">All types</option><option value="video">Videos</option><option value="channel">Channels and creators</option><option value="playlist">Playlists</option></select>
<select id="order" aria-label="Sort"><option value="relevance">Relevance</option><option value="viewCount">View count</option><option value="date">Newest</option></select>
<select id="days" aria-label="Upload date"><option value="">Any date</option><option value="1">Past 24 hours</option><option value="7">Past week</option><option value="30">Past month</option><option value="365">Past year</option></select>
<select id="length" aria-label="Duration"><option value="">Any length</option><option value="short">Under 4 min</option><option value="medium">4–20 min</option><option value="long">Over 20 min</option></select>
</div>
<nav id="tabs"></nav>
<section id="watch" hidden><iframe id="player" title="YouTube player" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" allowfullscreen></iframe><h2 id="now"></h2><p id="about"></p></section>
<h2 id="heading">Trending</h2>
<p id="msg" role="status"></p>
<div id="grid"></div>
<p><button id="more" hidden>Load more</button></p>
<footer>Data and playback from YouTube. By using this site you agree to the <a target="_blank" href="https://www.youtube.com/t/terms">YouTube Terms of Service</a>. See the <a target="_blank" href="https://policies.google.com/privacy">Google Privacy Policy</a>. This site uses YouTube API Services. Your API key, recent searches and last watched category are saved only in this browser; requests and the embedded player send data to Google, which may set cookies. <button id="clear">Clear saved data</button></footer>
</main>
<script>
const $=id=>document.getElementById(id);
const load=k=>{try{return localStorage.getItem(k)||''}catch{return ''}};
const save=(k,v)=>{try{localStorage.setItem(k,v)}catch{}};
let key=load('ytKey'), next='', current=null, run=0;
const cache=new Map();
const decode=s=>new DOMParser().parseFromString(s||'','text/html').documentElement.textContent;

async function api(path,params){
  if(!key) throw new Error('Add your API key to start.');
  const url='https://www.googleapis.com/youtube/v3/'+path+'?'+new URLSearchParams({...params,key});
  const hit=cache.get(url);
  if(hit && Date.now()-hit.time<600000) return hit.data;
  const res=await fetch(url), data=await res.json();
  if(!res.ok){
    const reason=data.error?.errors?.[0]?.reason||'';
    throw new Error(/quota|rateLimit/i.test(reason+res.status)||res.status===429
      ?'The API limit has been reached. Daily limits reset at midnight Pacific time.'
      :decode(data.error?.message)||'Request failed.');
  }
  cache.set(url,{data,time:Date.now()});
  return data;
}

// Adds full details (views, descriptions) to a page of results
async function details(items){
  const out={};
  for(const [kind,path,part] of [['video','videos','snippet,statistics'],['channel','channels','snippet,statistics,contentDetails'],['playlist','playlists','snippet']]){
    const ids=items.map(i=>i.id[kind+'Id']).filter(Boolean);
    if(ids.length) (await api(path,{part,id:ids.join(),maxResults:50})).items.forEach(x=>out[x.id]={...x,type:kind});
  }
  return items.map(i=>out[i.id.videoId||i.id.channelId||i.id.playlistId]).filter(Boolean);
}

function card(item){
  const s=item.snippet, b=document.createElement('button');
  b.className='card';
  const img=document.createElement('img');
  img.src=(s.thumbnails.medium||s.thumbnails.default||{}).url||''; img.alt=''; img.loading='lazy';
  b.append(img);
  const add=(tag,text)=>{const e=document.createElement(tag);e.textContent=text;b.append(e)};
  add('b',s.title);
  const views=item.statistics?.viewCount;
  add('span',[item.type==='channel'?'Channel':s.channelTitle, new Date(s.publishedAt).toLocaleDateString(), views&&Number(views).toLocaleString()+' views', item.type==='playlist'&&'Playlist'].filter(Boolean).join(', '));
  add('span',(s.description||'').slice(0,110));
  b.onclick=()=>play(item);
  return b;
}

function play(item){
  const list=item.type==='playlist'?item.id:item.contentDetails?.relatedPlaylists?.uploads;
  $('player').src='https://www.youtube.com/embed/'+(item.type==='video'?item.id+'?autoplay=1':'videoseries?list='+list);
  $('now').textContent=item.snippet.title;
  $('about').textContent=item.snippet.description;
  $('watch').hidden=false;
  $('watch').scrollIntoView({behavior:'smooth'});
  if(item.snippet.categoryId) save('ytCat',item.snippet.categoryId);
}

async function show(title,source,append){
  const id=++run;
  current={title,source};
  $('heading').textContent=title;
  if(!append) $('grid').replaceChildren();
  $('more').hidden=true;
  $('msg').textContent='Loading…';
  try{
    const page=await source(append?next:'');
    if(id!==run) return;
    next=page.next||'';
    $('grid').append(...page.items.map(card));
    $('msg').textContent=$('grid').children.length?'':'No results. Try different words or filters.';
    $('more').hidden=!next;
  }catch(e){
    if(id!==run) return;
    $('msg').textContent=e.message;
    $('more').hidden=!append;
  }
}

const popular=category=>async token=>{
  const p={part:'snippet,statistics',chart:'mostPopular',maxResults:24,regionCode:(navigator.language.split('-')[1]||'US')};
  if(category) p.videoCategoryId=category;
  if(token) p.pageToken=token;
  const d=await api('videos',p);
  return {items:d.items.map(x=>({...x,type:'video'})),next:d.nextPageToken};
};

function search(){
  const q=$('q').value.trim();
  if(!q) return;
  const days=$('days').value, length=$('length').value;
  if(length) $('type').value='video';
  const p={part:'snippet',q,type:$('type').value,order:$('order').value,maxResults:24,safeSearch:'moderate'};
  if(length) p.videoDuration=length;
  if(days) p.publishedAfter=new Date(Date.now()-days*864e5).toISOString();
  const recent=[q,...load('ytRecent').split('\n').filter(x=>x&&x!==q)].slice(0,10);
  save('ytRecent',recent.join('\n')); hints();
  show('Results for “'+q+'”',async token=>{
    const d=await api('search',token?{...p,pageToken:token}:p);
    return {items:await details(d.items),next:d.nextPageToken};
  });
}

function hints(){
  const all=new Set([...load('ytRecent').split('\n').filter(Boolean),'music videos','gaming highlights','cooking recipes','science explained','football highlights','coding tutorial']);
  $('hints').replaceChildren(...[...all].map(v=>new Option(v,v)));
}

for(const [name,cat] of [['Trending',''],['Music','10'],['Gaming','20'],['Film','1'],['Recommended',null]]){
  const b=document.createElement('button');
  b.textContent=name;
  b.onclick=()=>show(name,popular(cat===null?load('ytCat'):cat));
  $('tabs').append(b);
}
$('search').onsubmit=e=>{e.preventDefault();search()};
$('keyForm').onsubmit=e=>{e.preventDefault();key=$('key').value.trim();save('ytKey',key);$('keyForm').hidden=!!key;show('Trending',popular(''))};
$('more').onclick=()=>show(current.title,current.source,true);
$('clear').onclick=()=>{try{['ytKey','ytRecent','ytCat'].forEach(k=>localStorage.removeItem(k))}catch{}location.reload()};
$('keyForm').hidden=!!key;
hints();
show('Trending',popular(''));
</script>
</body>
</html>
