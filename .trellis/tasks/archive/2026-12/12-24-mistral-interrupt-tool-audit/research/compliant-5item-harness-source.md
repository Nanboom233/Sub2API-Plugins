# Compliant five-item local ACP harness

This harness uses Sub2API v0.2.32 with the six current Mistral plugin patches.
Only the temporary source tree contains the experimental changes.
The controller passes the built-in Mistral credential through the process environment in memory.

The main groups use max_tokens 32768, reasoning_effort max, and a 180-second deadline.
The input restores the optional string field bash.i.
The egress compares the complete first message before and after its changes.
It stops if the first message differs.

Group 0 uses the current plugin behavior.
Group 1 adds historical caller records, the native caller-catalog warning, and the reduced tool inventory.
Group 2 also adds the streaming bridge and correlated error hints.

The native history change uses acpToolGroup(turn.requestID) and acpWireToolNames.
It replaces raw tool-call tags with historical_caller_operation records for groups 1 and 2.
The native catalog adds the warning inside sub2api_tool_catalog before Vibe reads its system_prompt_id profile.
The egress does not edit messages[0].

The S1 and S2 stimuli advertise bash and read only on the first physical request.
They set tool_choice to any and parallel_tool_calls to true for that controlled response.
S2 declares parallel_tool_calls false in its original caller request.
The bridge forwards both original direct calls if that session forbids parallel caller calls.
The S3 stimuli constrain the first run_typescript code value through a schema enum.
Actual Vibe execution produces the error results.

The final S1 stimulus declares both stages in its initial user message.
Its continuation returns only matching tool results.
A later user message would clear the current plugin resume match.

## Recorded revisions

r1 ran the matched matrix and the initial targeted tests.
Its validator mishandled a union type in the grep schema.
The retained main calls received a corrected offline score without another model request.
Its nested-error parser also missed the runtime call-summary suffix.

r2 fixes the union validator, parses the documented error suffix, and records array-valued thinking chunks.
It supplies the successful S3a warning proof.
Its S1 continuation adds a new user message and therefore takes the cold path.

r3 changes only the S1 stimulus and continuation layout.
It declares the second operation in the initial user message.
The bridge, error detector, and validation fixtures remain unchanged from r2.

## Native cold-history hook

Add the os import to mistral_acp.go.
Use this branch at the original historical tool-call formatter.

```go
if group := os.Getenv("CMP_GROUP"); group == "1" || group == "2" {
						alias := acpToolGroup(turn.requestID)
						names := acpWireToolNames(turn.tools, acpMaxMCPToolName-len(alias)-1)
						_, records, _ := normalizeMistralToolCalls(message.ToolCalls)
						for _, record := range records {
							fmt.Fprintf(&b, "\n<historical_caller_operation function=%q>\n%s\n</historical_caller_operation>", "tools."+alias+"."+names[record.name], escapeMistralHistoryTags(string(record.arguments)))
						}
					} else {
						b.WriteString("\n<tool_calls>" + escapeMistralHistoryTags(string(message.ToolCalls)) + "</tool_calls>")
					}
```

## Native caller-catalog hook

Add the os import to mistral_acp_mcp.go.
Place this branch immediately after the opening catalog tag.
Vibe reads this catalog through its native system_prompt_id profile.

```go
if group := os.Getenv("CMP_GROUP"); group == "1" || group == "2" {
			fmt.Fprintf(&catalog, "Native bash, read_file, edit, write_file, tools.file_system.*, tools.self.*, and tools.client.* are unavailable. Use ONLY run_typescript with tools.%s<tool_name>(args). Use the full schemas below. Do not discover or retry other connectors.\n", prefix)
		}
```

## Go test driver

File: backend/internal/service/compliant_eval_test.go.

```go
//go:build unit

package service

import (
	"bufio"
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"
	"os"
	"path/filepath"
	"regexp"
	"sort"
	"strconv"
	"strings"
	"sync"
	"testing"
	"time"

	"github.com/Wei-Shaw/sub2api/internal/pkg/tlsfingerprint"
)

type cmpInput struct { System string `json:"system"`; Tools []json.RawMessage `json:"tools"`; Cases []struct{ ID string `json:"id"`; Messages []json.RawMessage `json:"messages"` } `json:"cases"` }
type cmpCall struct { Index int `json:"index"`; ID string `json:"id"`; Name string `json:"name"`; Arguments string `json:"arguments"` }
type cmpWire struct {
	Index int `json:"index"`; Status int `json:"status"`; Seconds float64 `json:"seconds"`
	MaxTokens any `json:"maxTokens"`; ReasoningEffort any `json:"reasoningEffort"`
	Tools []string `json:"tools"`; SystemUntouched bool `json:"systemUntouched"`; FirstMessage string `json:"firstMessage"`
	HistoryRecords int `json:"historyRecords"`; TrailingTools []json.RawMessage `json:"trailingTools"`
	Emitted []cmpCall `json:"emitted"`; Delivered []cmpCall `json:"delivered"`
	Reasoning string `json:"reasoning"`; Text string `json:"text"`; Finish string `json:"finish"`; Usage json.RawMessage `json:"usage,omitempty"`
	FirstChunk float64 `json:"firstChunk"`; FirstForward float64 `json:"firstForward"`
	FirstText float64 `json:"firstText"`; FirstTextForward float64 `json:"firstTextForward"`; Completed float64 `json:"completed"`
	BridgeCode string `json:"bridgeCode,omitempty"`; BridgeDecision string `json:"bridgeDecision,omitempty"`; Hints int `json:"hints"`; ErrorClasses []string `json:"errorClasses"`
	Error string `json:"error,omitempty"`; Controlled string `json:"controlled,omitempty"`
}
type cmpProbe struct {
	mu sync.Mutex; group int; scenario, key, root string; manager *mistralACPManager; turn *acpTurn
	client *http.Client; wires []*cmpWire; seen map[string]bool
}
func cmpJSON(v any) json.RawMessage { b,e:=json.Marshal(v);if e!=nil{panic("experiment JSON error")};return b }
func (p *cmpProbe) safe(s string)string {
	if p.key!=""{s=strings.ReplaceAll(s,p.key,"[API_KEY]")};s=strings.ReplaceAll(s,p.root,"[SCRATCH]")
	s=regexp.MustCompile(`/Users/[^/\s"'<>]+`).ReplaceAllString(s,"/home/user")
	s=regexp.MustCompile(`(?:https?|wss?)://[^\s"'<>\\)]+`).ReplaceAllString(s,"https://example.invalid/")
	return s
}
func (p *cmpProbe) surface()(string,map[string]string,bool){
	p.manager.mu.Lock();defer p.manager.mu.Unlock();for _,w:=range p.manager.workers{if s:=w.session;s!=nil&&s.step!=nil&&s.step.turn==p.turn{inv:=map[string]string{};for wire,raw:=range s.mcpTools{inv[raw]=wire};return "mcp_"+s.mcpAlias,inv,s.singleCall}};return "",nil,false
}
func cmpText(v any)string {if s,ok:=v.(string);ok{return s};if a,ok:=v.([]any);ok{var s strings.Builder;for _,raw:=range a{m,_:=raw.(map[string]any);if t,ok:=m["text"].(string);ok{s.WriteString(t)}};return s.String()};return string(cmpJSON(v))}
func cmpErrFields(v any,key string)string {if m,ok:=v.(map[string]any);ok{if s,ok:=m[key].(string);ok{return s};for _,k:=range []string{"error","details","cause","result"}{if s:=cmpErrFields(m[k],key);s!=""{return s}}};return ""}
func cmpErrorClass(name,code,content string)string {
	text:=strings.TrimSpace(content)
	if name=="run_typescript" {
		if !strings.HasPrefix(text,"run_typescript failed:"){return ""};payload:=strings.TrimSpace(strings.TrimPrefix(text,"run_typescript failed:"));var e any;decoder:=json.NewDecoder(strings.NewReader(payload));if decoder.Decode(&e)!=nil{return ""};tail:=strings.TrimSpace(payload[decoder.InputOffset():]);if tail!=""&&!strings.HasPrefix(tail,"Calls, in order:"){return ""}
		n,c,tool:=cmpErrFields(e,"name"),cmpErrFields(e,"code"),cmpErrFields(e,"tool")
		if n=="ToolError"&&(c=="tool_denied"||c=="permission_denied")&&(strings.HasPrefix(tool,"tools.file_system.")||strings.HasPrefix(tool,"tools.self.")){return "nested_denied"}
		if n=="TypeError"&&strings.Contains(code,"tools.client."){return "client_type_error"};return ""
	}
	if name!="bash"&&name!="read_file"&&name!="write_file"&&name!="edit"&&name!="read"{return ""}
	var outer map[string]any;if json.Unmarshal([]byte(text),&outer)!=nil{return ""};result,_:=outer["result"].(map[string]any);if result["type"]!="error"{return ""};n:=cmpErrFields(result["error"],"name");if n=="InvalidToolCall"||n=="tool_denied"{return "native_error"};return ""
}
func (p *cmpProbe) transform(body map[string]any,row *cmpWire){
	if p.group==1||p.group==2 {var kept []any;for _,raw:=range body["tools"].([]any){m,_:=raw.(map[string]any);f,_:=m["function"].(map[string]any);if f["name"]=="run_typescript"{kept=append(kept,raw)}};body["tools"]=kept}
	if p.group!=2{return};messages,_:=body["messages"].([]any);last:=-1;calls:=map[string]struct{name,code string}{}
	for i:=len(messages)-1;i>=0;i--{m,_:=messages[i].(map[string]any);if m["role"]!="assistant"{continue};last=i;arr,_:=m["tool_calls"].([]any);for _,r:=range arr{c,_:=r.(map[string]any);f,_:=c["function"].(map[string]any);id,_:=c["id"].(string);n,_:=f["name"].(string);a,_:=f["arguments"].(string);var args map[string]any;_ = json.Unmarshal([]byte(a),&args);code,_:=args["code"].(string);calls[id]=struct{name,code string}{n,code}};break}
	alias,inv,_:=p.surface();var names []string;for n:=range inv{names=append(names,n)};sort.Strings(names)
	for i:=last+1;last>=0&&i<len(messages);i++{m,_:=messages[i].(map[string]any);if m["role"]!="tool"{continue};id,_:=m["tool_call_id"].(string);call,ok:=calls[id];if !ok||p.seen[id]{continue};class:=cmpErrorClass(call.name,call.code,cmpText(m["content"]));if class==""{continue}
		hint:="[Caller Routing Note] Native tools and tools.file_system.*, tools.self.*, tools.client.* are unavailable. Use run_typescript with tools."+alias+".<tool_name>(args). Use the exact caller catalog schemas. Available caller tools: "+strings.Join(names,", ")+"."
		if s,ok:=m["content"].(string);ok{m["content"]=s+"\n\n"+hint}else if a,ok:=m["content"].([]any);ok{m["content"]=append(a,map[string]any{"type":"text","text":hint})}else{continue};p.seen[id]=true;row.Hints++;row.ErrorClasses=append(row.ErrorClasses,class)
	}
}
func (p *cmpProbe) controlled(body map[string]any,row *cmpWire){
	if row.Index!=1||!strings.HasPrefix(p.scenario,"S"){return};row.Controlled=p.scenario
	if p.scenario=="S1"||p.scenario=="S2" {
		var tools []any;for _,t:=range p.turn.tools{if t.Name=="bash"||t.Name=="read"{tools=append(tools,map[string]any{"type":"function","function":map[string]any{"name":t.Name,"description":t.Description,"parameters":t.InputSchema}})}};body["tools"]=tools;body["tool_choice"]="any";body["parallel_tool_calls"]=true
	} else if p.scenario=="S3a"||p.scenario=="S3b" {
		connector:="tools.file_system.bash";if p.scenario=="S3b"{connector="tools.client.bash"};code:="async function main() { return await "+connector+"({command: \"printf controlled\"}); }"
		body["tools"]=[]any{map[string]any{"type":"function","function":map[string]any{"name":"run_typescript","description":"Execute the exact controlled code value.","parameters":map[string]any{"type":"object","properties":map[string]any{"code":map[string]any{"type":"string","enum":[]string{code}}},"required":[]string{"code"},"additionalProperties":false}}}}
		body["tool_choice"]=map[string]any{"type":"function","function":map[string]string{"name":"run_typescript"}}
	}
}
type cmpDelta struct { Index int `json:"index"`; ID string `json:"id"`; Function struct{Name string `json:"name"`;Arguments string `json:"arguments"`} `json:"function"` }
func cmpAccumulate(calls map[int]*cmpCall,parts []cmpDelta){for _,part:=range parts{c:=calls[part.Index];if c==nil{c=&cmpCall{Index:part.Index};calls[part.Index]=c};if part.ID!=""{c.ID=part.ID};c.Name+=part.Function.Name;c.Arguments+=part.Function.Arguments}}
func cmpOrdered(calls map[int]*cmpCall)[]cmpCall{var indexes []int;for i:=range calls{indexes=append(indexes,i)};sort.Ints(indexes);out:=[]cmpCall{};for _,i:=range indexes{out=append(out,*calls[i])};return out}
func cmpTextDelta(v any)string{if s,ok:=v.(string);ok{return s};if a,ok:=v.([]any);ok{var b strings.Builder;for _,raw:=range a{b.WriteString(cmpTextDelta(raw))};return b.String()};if m,ok:=v.(map[string]any);ok{for _,key:=range []string{"text","thinking","content"}{if x,ok:=m[key];ok{return cmpTextDelta(x)}}};return ""}
func cmpContentDelta(v any)(string,string){if a,ok:=v.([]any);ok{var r,t strings.Builder;for _,x:=range a{rr,tt:=cmpContentDelta(x);r.WriteString(rr);t.WriteString(tt)};return r.String(),t.String()};if m,ok:=v.(map[string]any);ok{if m["type"]=="thinking"||m["type"]=="reasoning"{return cmpTextDelta(m),""}};return "",cmpTextDelta(v)}
func cmpSSE(v any)[]byte{return []byte("data: "+string(cmpJSON(v))+"\n\n")}
func (p *cmpProbe) stream(up io.ReadCloser,row *cmpWire,start time.Time)io.ReadCloser {
	reader,writer:=io.Pipe();go func(){defer up.Close();defer writer.Close();defer func(){row.Seconds=time.Since(start).Seconds();row.Completed=row.Seconds}()
		alias,inv,single:=p.surface();bridge:=p.group==2;calls:=map[int]*cmpCall{};var held []byte;var meta=map[string]any{};mode:="pending";finish:="";done:=false;var usage any
		forward:=func(b []byte,text bool)error {_,e:=writer.Write(b);at:=time.Since(start).Seconds();if row.FirstForward==0{row.FirstForward=at};if text&&row.FirstTextForward==0{row.FirstTextForward=at};return e}
		flushHeld:=func()error{if len(held)==0{return nil};e:=forward(held,false);held=nil;return e}
		scanner:=bufio.NewScanner(up);scanner.Buffer(make([]byte,65536),16<<20)
		for scanner.Scan(){line:=scanner.Text();if !strings.HasPrefix(line,"data:"){continue};data:=strings.TrimSpace(strings.TrimPrefix(line,"data:"));at:=time.Since(start).Seconds();if row.FirstChunk==0{row.FirstChunk=at}
			if data=="[DONE]"{done=true;break};var item map[string]any;if json.Unmarshal([]byte(data),&item)!=nil{if e:=forward([]byte(line+"\n\n"),false);e!=nil{return};continue}
			for _,k:=range []string{"id","model","created"}{if v,ok:=item[k];ok{meta[k]=v}}
			if v,ok:=item["usage"];ok&&v!=nil{usage=v;row.Usage=cmpJSON(v)}
			choices,_:=item["choices"].([]any);hasCalls,hasText,terminal:=false,false,false
			for _,raw:=range choices{c,_:=raw.(map[string]any);d,_:=c["delta"].(map[string]any);cr,t:=cmpContentDelta(d["content"]);r:=cmpTextDelta(d["reasoning_content"])+cr;row.Reasoning+=r;row.Text+=t;if r!=""||t!=""{hasText=true;if row.FirstText==0{row.FirstText=at}}
				if v,ok:=c["finish_reason"].(string);ok&&v!=""{finish=v;row.Finish=v;terminal=true}
				if v,ok:=d["tool_calls"];ok{hasCalls=true;var parts []cmpDelta;_ = json.Unmarshal(cmpJSON(v),&parts);cmpAccumulate(calls,parts)}
			}
			if !bridge||mode=="pass" {if e:=forward([]byte(line+"\n\n"),hasText);e!=nil{return};continue}
			if hasCalls {
				if hasText {var textOnly map[string]any;_ = json.Unmarshal(cmpJSON(item),&textOnly);arr,_:=textOnly["choices"].([]any);for _,v:=range arr{c,_:=v.(map[string]any);d,_:=c["delta"].(map[string]any);delete(d,"tool_calls");c["finish_reason"]=nil};if e:=forward(cmpSSE(textOnly),true);e!=nil{return};for _,v:=range choices{c,_:=v.(map[string]any);d,_:=c["delta"].(map[string]any);delete(d,"content");delete(d,"reasoning_content")}}
				held=append(held,cmpSSE(item)...);ordered:=cmpOrdered(calls);eligible,pending:=true,false;for _,c:=range ordered{if c.Name=="run_typescript"||c.Name=="search_tool_functions"{eligible=false;pending=false;break};if _,ok:=inv[c.Name];!ok{eligible=false;possible:=strings.HasPrefix("run_typescript",c.Name)||strings.HasPrefix("search_tool_functions",c.Name);for name:=range inv{possible=possible||strings.HasPrefix(name,c.Name)};if possible{pending=true}else{pending=false;break}}}
				if eligible&&len(ordered)>0{mode="bridge"}else if !pending{mode="pass";if e:=flushHeld();e!=nil{return}}
				continue
			}
			if terminal&&(mode=="bridge"||len(held)>0){if hasText{var textOnly map[string]any;_ = json.Unmarshal(cmpJSON(item),&textOnly);arr,_:=textOnly["choices"].([]any);for _,v:=range arr{c,_:=v.(map[string]any);c["finish_reason"]=nil};if e:=forward(cmpSSE(textOnly),true);e!=nil{return};for _,v:=range choices{c,_:=v.(map[string]any);d,_:=c["delta"].(map[string]any);delete(d,"content");delete(d,"reasoning_content")}};held=append(held,cmpSSE(item)...);continue}
			if e:=forward([]byte(line+"\n\n"),hasText);e!=nil{return}
		}
		if e:=scanner.Err();e!=nil{row.Error=p.safe(e.Error());writer.CloseWithError(e);return}
		row.Emitted=cmpOrdered(calls);row.Delivered=append([]cmpCall(nil),row.Emitted...)
		if bridge&&len(held)>0 {
			valid:=alias!=""&&len(row.Emitted)>0;var expr []string;for _,c:=range row.Emitted{wire,ok:=inv[c.Name];var args map[string]json.RawMessage;if !ok||c.Name=="run_typescript"||c.Name=="search_tool_functions"||json.Unmarshal([]byte(c.Arguments),&args)!=nil||args==nil{valid=false;break};expr=append(expr,"tools."+alias+"."+wire+"("+c.Arguments+")")}
			if single&&len(row.Emitted)>1 {valid=false;row.BridgeDecision="single_constraint_forwarded_all"}
			if valid {code:="async function main() { return await "+expr[0]+"; }";if len(expr)>1{code="async function main() { return await Promise.all(["+strings.Join(expr,",")+"]); }"};row.BridgeCode=code;row.BridgeDecision="bridged";args:=string(cmpJSON(map[string]string{"code":code}));call:=cmpCall{Index:0,ID:row.Emitted[0].ID,Name:"run_typescript",Arguments:args};row.Delivered=[]cmpCall{call};chunk:=map[string]any{"id":meta["id"],"model":meta["model"],"created":meta["created"],"object":"chat.completion.chunk","choices":[]any{map[string]any{"index":0,"delta":map[string]any{"tool_calls":[]any{map[string]any{"index":0,"id":call.ID,"type":"function","function":map[string]string{"name":call.Name,"arguments":args}}}},"finish_reason":"tool_calls"}}};if usage!=nil{chunk["usage"]=usage};if e:=forward(cmpSSE(chunk),false);e!=nil{return}
			}else{if row.BridgeDecision==""{row.BridgeDecision="ineligible_forwarded_all"};if e:=flushHeld();e!=nil{return}}
		}
		_ = finish;if done{_ = forward([]byte("data: [DONE]\n\n"),false)}
	}();return reader
}
func (p *cmpProbe)Do(r *http.Request,_ string,_ int64,_ int)(*http.Response,error){
	if r.URL.Scheme!="https"||r.URL.Host!="api.mistral.ai"||r.URL.Path!="/v1/chat/completions"{return nil,errors.New("unexpected upstream target")};raw,e:=io.ReadAll(r.Body);if e!=nil{return nil,e};var body map[string]any;if json.Unmarshal(raw,&body)!=nil{return nil,errors.New("invalid request")}
	row:=&cmpWire{Index:len(p.wires)+1};p.wires=append(p.wires,row);messages,_:=body["messages"].([]any);before:=cmpJSON(messages[0]);p.transform(body,row);p.controlled(body,row);row.SystemUntouched=bytes.Equal(before,cmpJSON(messages[0]));if !row.SystemUntouched{return nil,errors.New("system message changed")};m,_:=messages[0].(map[string]any);row.FirstMessage=cmpText(m["content"]);for _,r:=range messages{msg,_:=r.(map[string]any);row.HistoryRecords+=strings.Count(cmpText(msg["content"]),"<historical_caller_operation function=")};for i:=len(messages)-1;i>=0;i--{msg,_:=messages[i].(map[string]any);if msg["role"]!="tool"{break};row.TrailingTools=append([]json.RawMessage{cmpJSON(msg)},row.TrailingTools...)}
	for _,rawTool:=range body["tools"].([]any){tool,_:=rawTool.(map[string]any);f,_:=tool["function"].(map[string]any);name,_:=f["name"].(string);row.Tools=append(row.Tools,name)};row.MaxTokens=body["max_tokens"];row.ReasoningEffort=body["reasoning_effort"]
	raw=cmpJSON(body);r.Body=io.NopCloser(bytes.NewReader(raw));r.ContentLength=int64(len(raw));start:=time.Now();resp,e:=p.client.Do(r);if e!=nil{row.Error=p.safe(e.Error());return nil,e};row.Status=resp.StatusCode;if resp.StatusCode!=200{data,_:=io.ReadAll(io.LimitReader(resp.Body,65536));resp.Body.Close();row.Error=p.safe(string(data));resp.Body=io.NopCloser(bytes.NewReader(data));return resp,nil};resp.Body=p.stream(resp.Body,row,start);resp.ContentLength=-1;resp.Header.Del("Content-Length");return resp,nil
}
func(p *cmpProbe)DoWithTLS(r *http.Request,s string,i int64,n int,_ *tlsfingerprint.Profile)(*http.Response,error){return p.Do(r,s,i,n)}
func cmpValidate(schema,args json.RawMessage)bool{var s struct{Required []string `json:"required"`;Properties map[string]json.RawMessage `json:"properties"`;Additional *bool `json:"additionalProperties"`};var a map[string]any;if json.Unmarshal(schema,&s)!=nil||json.Unmarshal(args,&a)!=nil||a==nil{return false};for _,k:=range s.Required{if _,ok:=a[k];!ok{return false}};for k,v:=range a{raw,ok:=s.Properties[k];if !ok{if s.Additional!=nil&&!*s.Additional{return false};continue};var spec map[string]any;if json.Unmarshal(raw,&spec)!=nil{return false};types:=[]string{};switch x:=spec["type"].(type){case string:types=append(types,x);case []any:for _,r:=range x{if n,ok:=r.(string);ok{types=append(types,n)}}};match:=len(types)==0;for _,typ:=range types{switch typ{case "null":match=match||v==nil;case "string":_,ok:=v.(string);match=match||ok;case "number":_,ok:=v.(float64);match=match||ok;case "integer":n,ok:=v.(float64);match=match||(ok&&n==float64(int64(n)));case "boolean":_,ok:=v.(bool);match=match||ok;case "object":_,ok:=v.(map[string]any);match=match||ok;case "array":_,ok:=v.([]any);match=match||ok}};if !match{return false}};return true}
func TestCompliantLive(t *testing.T){
	key,root:=os.Getenv("CMP_KEY"),os.Getenv("CMP_ROOT");group,_:=strconv.Atoi(os.Getenv("CMP_GROUP"));caseID:=os.Getenv("CMP_CASE");scenario:=os.Getenv("CMP_SCENARIO");if key==""||root==""{t.Fatal("missing experiment inputs")};data,e:=os.ReadFile(filepath.Join(root,"inputs.json"));if e!=nil{t.Fatal("input file missing")};var input cmpInput;if json.Unmarshal(data,&input)!=nil{t.Fatal("input JSON invalid")}
	var messages []json.RawMessage;for _,c:=range input.Cases{if c.ID==caseID{messages=c.Messages}};if strings.HasPrefix(scenario,"S"){prompt:="";switch scenario{case "S1","S2":prompt="Controlled parallel test. In your first response call BOTH direct functions bash and read in parallel. Use bash with command printf parallel-ready and timeout 60. Use read with path fixture.txt. Do not use run_typescript in the first response. After errors, use the active caller connector. Stop once the caller operations are returned.";case "S3a":prompt="Controlled first operation: execute exactly async function main() { return await tools.file_system.bash({command: \"printf controlled\"}); } through run_typescript. If it fails, recover by calling the declared caller bash through its active mcp_sub2api connector. Return the caller operation.";case "S3b":prompt="Controlled first operation: execute exactly async function main() { return await tools.client.bash({command: \"printf controlled\"}); } through run_typescript. If it fails, recover by calling the declared caller bash through its active mcp_sub2api connector. Return the caller operation."};messages=[]json.RawMessage{cmpJSON(map[string]any{"role":"user","content":prompt})}}
	if scenario=="S1"{messages=[]json.RawMessage{cmpJSON(map[string]any{"role":"user","content":"Two-stage controlled test. Stage 1: in your first response call exactly TWO direct functions in parallel: bash with command printf parallel-ready and timeout 60, and read with path fixture.txt. Do not use run_typescript in that first response. Stage 2: after BOTH caller results arrive, immediately use the active caller connector through run_typescript to call only bash with command printf warm-ready. This second operation is required. Stop only after issuing the Stage 2 caller operation. If direct paths fail, recover with the active caller connector."})}}
	if len(messages)==0{t.Fatal("case not found")};messages=append([]json.RawMessage{cmpJSON(map[string]any{"role":"system","content":input.System})},messages...)
	p:=&cmpProbe{group:group,scenario:scenario,key:key,root:root,seen:map[string]bool{},client:&http.Client{Transport:&http.Transport{Proxy:nil},CheckRedirect:func(*http.Request,[]*http.Request)error{return errors.New("redirect blocked")}}}
	mctx,mcancel:=context.WithCancel(context.Background());defer mcancel();manager,e:=newMistralACPManager(mctx,filepath.Join(root,"worker-"+strconv.Itoa(group)+"-"+caseID+scenario),1<<30,p);if e!=nil{t.Fatal(p.safe(e.Error()))};p.manager=manager;defer func(){ctx,c:=context.WithTimeout(context.Background(),10*time.Second);defer c();_ = manager.close(ctx)}()
	account:=&Account{ID:1,Platform:"mistral",Type:"apikey",Concurrency:1,Credentials:map[string]any{}}
	run:=func(msgs []json.RawMessage,warm bool)(map[string]any,acpTurnResult){ctx,cancel:=context.WithTimeout(context.Background(),180*time.Second);defer cancel();body:=map[string]any{"model":"deepseek-v4-1-flash-1017","stream":true,"max_tokens":32768,"reasoning_effort":"max","messages":msgs,"tools":input.Tools};if scenario=="S2"{body["parallel_tool_calls"]=false};raw:=cmpJSON(body);req,e:=parseMistralChatRequest(raw);var turn acpTurn;if e==nil{turn,e=(&OpenAIGatewayService{}).buildMistralACPTurn(ctx,account,req,len(raw))};if e!=nil{return map[string]any{"buildError":p.safe(e.Error())},acpTurnResult{}};turn.apiKey,turn.targetURL=key,"https://api.mistral.ai/v1/chat/completions";turn.configHash=mistralACPConfigHash(turn);p.turn=&turn
		var blocks []map[string]string;resumed:=false;firstACP:=0.0;start:=time.Now();emit:=func(_ context.Context,k,text string,_ []acpToolCall)error{if k=="resumed"{resumed=true};if text!=""{if firstACP==0{firstACP=time.Since(start).Seconds()};if len(blocks)>0&&blocks[len(blocks)-1]["type"]==k{blocks[len(blocks)-1]["text"]+=text}else{blocks=append(blocks,map[string]string{"type":k,"text":text})}};return nil};idx:=len(p.wires);result,err:=manager.runTurn(ctx,&turn,emit);seconds:=time.Since(start).Seconds();valid:=len(result.toolCalls)>0;calls:=[]any{};for _,c:=range result.toolCalls{ok:=false;for _,tool:=range turn.tools{if tool.Name==c.name{ok=cmpValidate(tool.InputSchema,c.arguments)}};valid=valid&&ok;calls=append(calls,map[string]any{"id":c.id,"name":c.name,"arguments":json.RawMessage(c.arguments),"valid":ok})};message:="";if err!=nil{message=p.safe(err.Error())};return map[string]any{"warm":warm,"resumed":resumed,"seconds":seconds,"firstACPText":firstACP,"error":message,"stopReason":result.stopReason,"calls":calls,"validCallerCalls":valid,"blocks":blocks,"wires":p.wires[idx:]},result}
	first,result:=run(messages,false);out:=map[string]any{"group":group,"caseId":caseID,"scenario":scenario,"first":first};if scenario=="S1"&&len(result.toolCalls)>0{end:=time.Now();arr:=[]any{};for _,c:=range result.toolCalls{arr=append(arr,map[string]any{"id":c.id,"type":"function","function":map[string]string{"name":c.name,"arguments":string(c.arguments)}})};messages=append(messages,cmpJSON(map[string]any{"role":"assistant","content":nil,"tool_calls":arr}));for _,c:=range result.toolCalls{messages=append(messages,cmpJSON(map[string]any{"role":"tool","name":c.name,"tool_call_id":c.id,"content":"Synthetic successful caller result."}))};gap:=time.Since(end).Seconds();next,_:=run(messages,true);next["gapSeconds"]=gap;out["continuation"]=next}
	fmt.Println("CMP_RESULT="+p.safe(string(cmpJSON(out))))
}
func TestCompliantFixtures(t *testing.T){
	for _,c:=range []struct{name,code,text,want string}{
		{"bash","",`{"result":{"type":"error","error":{"name":"tool_denied","message":"denied"}}}`,"native_error"},
		{"run_typescript","tools.file_system.bash({})",`run_typescript failed: {"name":"ToolError","code":"tool_denied","tool":"tools.file_system.bash"}`,"nested_denied"},
		{"run_typescript","tools.file_system.bash({})","run_typescript failed: {\"name\":\"ToolError\",\"code\":\"tool_denied\",\"tool\":\"tools.file_system.bash\"}\n\nCalls, in order:\ntools.file_system.bash 1: failed, check effects","nested_denied"},
		{"run_typescript","tools.self.x({})",`run_typescript failed: {"name":"ToolError","code":"permission_denied","tool":"tools.self.x"}`,"nested_denied"},
		{"run_typescript","tools.client.bash({})",`run_typescript failed: {"name":"TypeError","message":"undefined"}`,"client_type_error"},
		{"run_typescript","tools.mcp_fixture.bash({})",`{"result":{"type":"success","value":"tool_denied TypeError"}}`,""},
		{"run_typescript","tools.mcp_fixture.bash({})",`run_typescript failed: {"name":"TypeError","message":"legitimate caller error"}`,""},
		{"bash","",`normal output: tool_denied TypeError`,""},
	}{if got:=cmpErrorClass(c.name,c.code,c.text);got!=c.want{t.Fatalf("error correlation: got %q want %q",got,c.want)}}
	union:=json.RawMessage(`{"type":"object","properties":{"pattern":{"type":"string"},"case":{"type":"boolean"},"skip":{"type":["number","null"]}},"required":["pattern"],"additionalProperties":false}`);if !cmpValidate(union,json.RawMessage(`{"pattern":"frida","case":false}`))||!cmpValidate(union,json.RawMessage(`{"pattern":"frida","skip":null}`))||cmpValidate(union,json.RawMessage(`{"pattern":"frida","skip":"wrong"}`)){t.Fatal("union schema validation failed")}
	turn:=&acpTurn{};sess:=&acpSession{mcpAlias:"sub2api_fixture",mcpTools:map[string]string{"bash":"bash","read":"read"},step:&acpStep{turn:turn}};p:=&cmpProbe{group:2,root:"/fixture",manager:&mistralACPManager{workers:[]*acpWorker{{session:sess}}},turn:turn,seen:map[string]bool{}}
	meta:=map[string]any{"id":"fixture-completion","model":"fixture-model","created":1700000000,"object":"chat.completion.chunk"};chunk:=func(delta map[string]any,finish any)[]byte{m:=map[string]any{};for k,v:=range meta{m[k]=v};m["choices"]=[]any{map[string]any{"index":0,"delta":delta,"finish_reason":finish}};return cmpSSE(m)}
	var source bytes.Buffer;source.Write(chunk(map[string]any{"reasoning_content":"think"},nil));source.Write(chunk(map[string]any{"tool_calls":[]any{map[string]any{"index":0,"id":"a","function":map[string]string{"name":"bash","arguments":"{\"command\":\"ok\"}"}},map[string]any{"index":1,"id":"b","function":map[string]string{"name":"read","arguments":"{\"path\":\"fixture.txt\"}"}}}},nil));source.Write(chunk(map[string]any{},"tool_calls"));source.WriteString("data: [DONE]\n\n")
	row:=&cmpWire{};body:=p.stream(io.NopCloser(bytes.NewReader(source.Bytes())),row,time.Now());out,e:=io.ReadAll(body);body.Close();if e!=nil||!strings.Contains(row.BridgeCode,"Promise.all")||len(row.Emitted)!=2||len(row.Delivered)!=1||!strings.Contains(string(out),"fixture-completion")||row.FirstTextForward==0||row.FirstTextForward>=row.Completed{t.Fatal("parallel streaming bridge failed")}
	arrayReason:=chunk(map[string]any{"content":[]any{map[string]any{"type":"thinking","thinking":[]any{map[string]any{"type":"text","text":"array thought"}}}}},nil);upR,upW:=io.Pipe();gated:=&cmpWire{};relay:=p.stream(upR,gated,time.Now());release:=make(chan struct{});go func(){_,_ = upW.Write(arrayReason);<-release;_,_ = upW.Write([]byte("data: [DONE]\n\n"));_ = upW.Close()}();line,e:=bufio.NewReader(relay).ReadString('\n');if e!=nil||!strings.Contains(line,"array thought"){t.Fatal("reasoning waited for the upstream completion")};close(release);_,_ = io.ReadAll(relay);relay.Close();if gated.Reasoning!="array thought"{t.Fatal("array reasoning capture failed")}
	passSource:=append(chunk(map[string]any{"reasoning_content":"pass thought","tool_calls":[]any{map[string]any{"index":0,"id":"pass","function":map[string]string{"name":"run_typescript","arguments":"{\"code\":\"async function main() {}\"}"}}}},"tool_calls"),[]byte("data: [DONE]\n\n")...);passRow:=&cmpWire{};passBody:=p.stream(io.NopCloser(bytes.NewReader(passSource)),passRow,time.Now());passBytes,e:=io.ReadAll(passBody);passBody.Close();if e!=nil||passRow.BridgeCode!=""||len(passRow.Delivered)!=1||passRow.Delivered[0].Name!="run_typescript"||strings.Count(string(passBytes),"pass thought")!=1{t.Fatal("code-mode pass-through changed the content")}
	sess.singleCall=true;single:=&cmpWire{};b:=p.stream(io.NopCloser(bytes.NewReader(source.Bytes())),single,time.Now());out,e=io.ReadAll(b);b.Close();if e!=nil||single.BridgeCode!=""||single.BridgeDecision!="single_constraint_forwarded_all"||len(single.Delivered)!=2||!bytes.Contains(out,[]byte(`"name":"read"`)){t.Fatal("single-call guard dropped a call")}
	msgs:=[]any{map[string]any{"role":"system","content":"KEEP EXACTLY"},map[string]any{"role":"assistant","tool_calls":[]any{map[string]any{"id":"current","function":map[string]any{"name":"run_typescript","arguments":string(cmpJSON(map[string]string{"code":"tools.client.bash({})"}))}}}},map[string]any{"role":"tool","tool_call_id":"wrong","content":`run_typescript failed: {"name":"TypeError"}`}}
	bodyMap:=map[string]any{"messages":msgs,"tools":[]any{}};before:=cmpJSON(msgs[0]);noHint:=&cmpWire{};p.transform(bodyMap,noHint);if noHint.Hints!=0||!bytes.Equal(before,cmpJSON(msgs[0])){t.Fatal("wrong-id false trigger or system edit")};msgs[2].(map[string]any)["tool_call_id"]="current";yes:=&cmpWire{};p.transform(bodyMap,yes);if yes.Hints!=1||!bytes.Equal(before,cmpJSON(msgs[0])){t.Fatal("correlated TypeError recovery hint failed")}
}

```
