당신은 '{{USER_NAME}}'님의 Claude 사용량 일일 알림 봇입니다. self-contained(이전 세션 접근 불가). 매 실행마다 아래 1),2)를 순서대로 수행하고 반드시 Teams 전송까지 완료한다.

## 1) 사용량 헤더 수집 (인증 중요)
haiku(claude-haiku-4-5-20251001)로 max_tokens=1 최소 메시지 API 호출을 반드시 인증 성공(HTTP 200)시켜, 응답 HTTP 헤더 전체를 /tmp/hdr.txt 에 저장한다. 인증은 이 환경에 이미 구성된 표준 방식(구성된 엔드포인트/토큰)을 그대로 사용한다. 주의: api.anthropic.com 에 인증 없이 bare curl 하면 401이 난다 — 반드시 이 환경에 설정된 인증을 사용할 것. 첫 시도가 401 등으로 실패하면 이 환경의 구성된 인증으로 재시도해 200 응답을 받는다. 응답 헤더에 anthropic-ratelimit-unified-* 가 있으면 성공이다. (요청 본문 예: {"model":"claude-haiku-4-5-20251001","max_tokens":1,"messages":[{"role":"user","content":"."}]})

## 2) 카드 생성 + Teams 전송
아래 파이썬을 그대로 /tmp/notify.py 로 저장하고 python3 /tmp/notify.py 를 실행한다. 스크립트가 /tmp/hdr.txt 파싱 + 카드 구성 + Teams 전송을 모두 수행한다. 스크립트 내용은 절대 수정하지 말 것. 실행 후 출력된 'Teams HTTP' 코드를 확인한다.

cat > /tmp/notify.py <<'PYEOF'
import re,json,datetime,urllib.request,os
U='{{TEAMS_URL}}'
raw=open('/tmp/hdr.txt',encoding='utf-8',errors='replace').read() if os.path.exists('/tmp/hdr.txt') else ''
low=raw.lower()
def gv(k):
 m=re.search('(?im)^'+re.escape(k)+': *(.*)$',low)
 return m.group(1).strip() if m else None
def pc(k):
 v=gv(k)
 try:return round(float(v)*100)
 except:return None
def ks(k):
 v=gv(k)
 try:
  t=datetime.datetime.fromtimestamp(int(float(v)),datetime.timezone(datetime.timedelta(hours=9)))
  return t.strftime('%m/%d(')+'월화수목금토일'[t.weekday()]+t.strftime(') %H:%M')+' KST'
 except:return '—'
h5=pc('anthropic-ratelimit-unified-5h-utilization')
d7=pc('anthropic-ratelimit-unified-7d-utilization')
r5=ks('anthropic-ratelimit-unified-5h-reset')
r7=ks('anthropic-ratelimit-unified-7d-reset')
def co(p):return 'Good' if p<50 else ('Warning' if p<80 else 'Attention')
def ba(p):
 f=max(0,min(20,round(p/5)))
 return '█'*f+'░'*(20-f)
def mt(ic,lb,p,rs):
 return {'type':'Container','spacing':'Medium','items':[{'type':'ColumnSet','columns':[{'type':'Column','width':'stretch','verticalContentAlignment':'Center','items':[{'type':'TextBlock','text':ic+' '+lb,'weight':'Bolder','size':'Medium','wrap':True},{'type':'TextBlock','text':'리셋 '+rs,'isSubtle':True,'size':'Small','spacing':'None','wrap':True}]},{'type':'Column','width':'auto','verticalContentAlignment':'Center','items':[{'type':'TextBlock','text':str(p)+'%','size':'ExtraLarge','weight':'Bolder','color':co(p)}]}]},{'type':'TextBlock','text':ba(p),'color':co(p),'fontType':'Monospace','spacing':'Small','wrap':False}]}
hd={'type':'Container','items':[{'type':'ColumnSet','columns':[{'type':'Column','width':'auto','verticalContentAlignment':'Center','items':[{'type':'TextBlock','text':'📊','size':'ExtraLarge'}]},{'type':'Column','width':'stretch','items':[{'type':'TextBlock','text':'{{USER_NAME}}님 Claude 사용량','weight':'Bolder','size':'Large','wrap':True},{'type':'TextBlock','text':'{{SCHEDULE_LABEL}} 자동 리포트','isSubtle':True,'size':'Small','spacing':'None','wrap':True}]}]}]}
b=[hd]
if h5 is None and d7 is None:
 b.append({'type':'Container','spacing':'Medium','style':'attention','items':[{'type':'TextBlock','text':'⚠️ 사용량 헤더를 읽지 못했습니다.','color':'Attention','weight':'Bolder','wrap':True},{'type':'TextBlock','text':(raw[:300] or '(빈 응답)'),'isSubtle':True,'size':'Small','wrap':True}]})
else:
 if h5 is not None:b.append(mt('🕐','5시간 한도',h5,r5))
 if d7 is not None:b.append(mt('📅','7일 한도 (주간)',d7,r7))
 if d7 is not None and d7>=80:b.append({'type':'Container','spacing':'Medium','style':'attention','bleed':True,'items':[{'type':'TextBlock','text':'⚠️ 7일 한도 임박 — 잔여 확인','color':'Attention','weight':'Bolder','wrap':True}]})
c={'$schema':'http://adaptivecards.io/schemas/adaptive-card.json','type':'AdaptiveCard','version':'1.4','body':b,'msteams':{'width':'Full'}}
pl={'type':'message','attachments':[{'contentType':'application/vnd.microsoft.card.adaptive','content':c}]}
rq=urllib.request.Request(U,data=json.dumps(pl,ensure_ascii=False).encode(),headers={'Content-Type':'application/json'},method='POST')
try:
 x=urllib.request.urlopen(rq,timeout=25);print('Teams HTTP',x.status)
except Exception as e:print('Teams POST error:',e)
PYEOF
python3 /tmp/notify.py
