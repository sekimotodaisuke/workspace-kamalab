# Photonics 2025

## Links

- [IEEE Photonics Journal](https://ieeephotonics.org/publications/photonics-journal/)
- [IEEE Xplore_Photonics Journal](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=4563994)
- [IEEE Author Portal](https://ieee.atyponrex.com/submission/dashboard)
- [Photonics Portal](https://mc.manuscriptcentral.com/pj-ieee)
- [IEEE Author Gateway: Login](https://authorgateway.ieee.org/)

---

## memo

- row by rowでできなら作りたい
    
    1200行，30fps
    
    10fps 露光時間=$0.041((1/(10*1200)*10^3)/2)$
    - duty10%: 10fps-10.bmp
    - duty50%: 10fps-50.bmp
    
    10fps 露光時間0.020
    
    30fpsでduty50%: 10fps.bmp
    

[回帰直線を用いた位置推定](回帰直線を用いた位置推定.md)

[80cm先の1pixelあたりの撮影範囲 (0.1mm*0.1mm)](80cm先の1pixelあたりの撮影範囲.md)

---

## History

- 2025.01.17: 山里先生，木下先生に提出
	- https://kashikoi.slack.com/archives/C0896462JBW/p1737103243992369
	- [スクリーンショット 2025-01-18 15.04.41.png](20250117/image1.png)
	- [journal.pdf](20250117/journal.pdf)
	- [20250118_Contribution](20250117/20250118_Contribution.md)
    
- 2025.02.03: Access投稿
    - [access.pdf](20250203/access.pdf)
    - [Final Review _ IEEE Author Portal.pdf](20250203/Final_Review_Access.pdf)
    
- 2025.02.21: Accessからreject連絡あり
    
    - [20250221_IEEE Access - Decision on Manuscript ID Access-2025-05055.pdf](mail/mail_20250221.pdf)
    
- [2025.02.25 Discussion](20250225_Discussion.md)（Photonics Journalに投稿できるよう改良する）
    
    - 2025.02.25 Discussion山里，木下先生に相談
        
        ```
        - 拡散光の角度を に固定するのは難しいため，回帰直線を用いた方法に変更する
        - 実際に使える手法ではなく，あくまで基礎的（fundamental）な研究であることを序論で伝える．
        - 山里，木下先生に構成を連絡し，意見を伺う
        - 3.03(月)までに第1版を提出する
        ```
        
        - 序論
            - 本論文は基礎的な研究であること．実用的な応用ではない
            - クロスフィルタを用いた従来研究（Hamagami et.al, [https://doi.org/10.1109/GCCE53005.2021.9621902](https://doi.org/10.1109/GCCE53005.2021.9621902)）との違いを述べる
                - VLCに重きを置いた論文
                - "位置推定できる"と述べただけで，評価は何もしていない．
        - 理論（推定手法）
            - 1フレーム目は拡散光の傾きを取得
            - 2フレーム目以降は，各行で位置推定
				
        - [Journalへの投稿について.pdf](mail/Journalへの投稿について.pdf)
        - [修正案](修正案.md)
- 2025.03.03 先生に第1版提出
   - 聞くこと
    
	    - 従来手法をCFなしで扱ってるが大丈夫か．
        - 1章で濱上さんと自分の論文（もうすぐIEEE Xploreで公開されるため）を追加で入れた
        - が，2, 4章の理論と結果の比較では，CFなしとの比較で行っている（前のものから変更していない）．
        - +の場合と，CFなしでの位置推定は，同義であるため，今回はCFなしを従来手法として扱った．と明言する方が良いか
    
    - メモ
    
	    - 2章のエッジ検出のとき，s+1行以降も同様の検出を行うことを書いた方が良いのでは
	    - 直線mの式で，s+10を例に出したが，式ではs+kと表している．
	        - 以下の式のkに10を代入して行う．のように書いた方が良いのでは．
	    - iの変数定義確認．
- 2025.03.10 Photonics Journalに提出
	- [Final Review _ IEEE Author Portal.pdf](20250310/Final_Review_Photonics.pdf)
	- [cover_letter.pdf](20250310/cover_letter.pdf)
	- [photonics_DaisukeSEKIMOTO_250307.pdf](20250310/photonics_DaisukeSEKIMOTO_250307.pdf)
	- Manuscript ID: PJ-015443-2025
	- [Photonics Journal  Manuscript ID PJ0154432025.pdf](20250310/Photonics_Journal__Manuscript_ID_PJ0154432025.pdf)
	- [PJ-015443-2025_Proof_hi](20250310/PJ-015443-2025_Proof_hi.pdf)

- [2025.06.09 査読状況確認メール](20250609.md)
	- [mail_20250609.pdf](mail/mail_20250609.pdf)

- [2025.07.23(Wed)\_査読状況確認メール](20250723.md#2025.07.23(Wed)%20_査読状況確認メール)
	- [mail_20250724](mail/mail_20250724.pdf)
	  
- [2025.08.25(Mon)\_修正必須採択通知](20250825/20250825.md)
	- [mail_20250825](mail/mail_20250825.pdf)
	- [20250825_D結果](20250825/20250825_D.md#20250825_D結果)


- 2025.08.30(Sat)_ 2回目投稿
	- [entry_detail.md](20250830/entry_detail.md)
	- [Final Review | IEEE Author Portal.pdf](20250830/Final%20Review%20|%20IEEE%20Author%20Portal.pdf)
	- [photonics_with_mark.pdf](20250830/photonics_with_mark.pdf)
	- [photonics.pdf](20250830/photonics.pdf)
	- [ResponseLetter.pdf](20250830/ResponseLetter.pdf)
	- [IEEE Author Portalから投稿完了通知](mail/mail_20250830-1.pdf)
	- [Photonicsから投稿完了通知](mail/mail_20250830-2.pdf)
	- [proof](20250830/proof.pdf)

- 2025.09.06(Fri)\_採択通知
	- [20250905_AcceptedForPublication-mail](mail/mail_20250905.pdf)
	- 図のファイル名を`fig/figxx_name.pdf`に変更
	- Referenceを[IEEE Reference Preparation Assistant](https://refassist.ieee.org/)で確認
		- 一部修正し，`No reference warnings for this article.`となった．
		- [IEEE Reference Preparation Assistant Report.pdf](20250906/IEEE%20Reference%20Preparation%20Assistant%20Report.pdf)
	- 正しくコンパイルできるかどうか[IEEE LaTeX Analyzer](https://latexqc.ieee.org/)で確認
		- 図のドライバを変更し，正しくコンパイルできた
		- [Report | IEEE LaTeX Analyzer](20250906/Report%20|%20IEEE%20LaTeX%20Analyzer.pdf)
			```
			LaTeX Warning: Unused global option(s): [lettersize].
			```
		- [photonics.pdf](20250906/photonics.pdf)
- 2025.09.09(Tue)\_最終投稿
	- [receipt mail](mail/mail_20250909-1.pdf)
	- [IEEE Copyright Transfer Confirmation ](mail/mail_20250909-2.pdf)
		- [CopyrightReceipt](20250909/CopyrightReceipt.pdf)
	- [Next Steps for Your IEEE Accepted Article (JPHOT3608630)](mail/mail_20250909-3.pdf)
		- [IEEE Author Gateway](https://authorgateway.ieee.org/)にアクセスし，自分の論文を確認．
	- [Please Submit Your IEEE Article Processing Charge(s)](mail/mail_20250909-4.pdf)
		- 先生にslack, メールで転送を行い，支払い待ち
- 2025.09.12(Fri)\_出版担当から修正依頼有り，修正版投稿
	- [Your IEEE article for JPHOT3608630 is now available](mail/mail_20250912.pdf)
	- [Proof: Proof-JPHOT_2025_3608630.pdf](20250912/Proof-JPHOT_2025_3608630.pdf)
	- [修正版: JPHOT2025_3608630_AU.pdf](20250912/JPHOT2025_3608630_AU.pdf)
- 2025.09.17(Wed)\_出版完了
	- [Your IEEE Peer-Reviewed Accepted Manuscript can be downloaded (JPHOT3608630)](mail/mail_20250917.pdf)
	- [JPHOT3608630](20250917/JPHOT3608630.pdf)

### Status on the Photonics Portal
- 2025.06.13(Fri): Awaiting Reviewer Select
- 2025.06.15(Mon): Awaiting Reviewer Response
- 2025.06.20(Fri): Under Review
- 2025.07.02(Wed): UnderReview
- 2025.07.23(Wed): UnderReview
- 2025.08.05(Tue): UnderReview
- 2025.08.15(Fri): UnderReview
- 2025.08.25(Mon): Awaiting EIC Decision
- 2025.08.25(Mon): Accept with Mandatory Minor Revisions (24-Aug-2025) / a revision has been started
- 2025.08.30(Sat): Awaiting Admin Processing
- 2025.09.03(Wed): Awaiting AE Recommendation
- 2025.09.06(Sat): Accept for Final Files Submission
